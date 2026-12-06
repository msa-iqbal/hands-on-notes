# Remove Sensitive Files from Git History

Removing a sensitive file from a Git repository requires more than deleting it from the working directory. Git stores committed snapshots as objects, so a file deleted in a later commit may still exist in earlier commits and remain accessible through repository history.

This recipe explains how to remove sensitive files from Git history, rewrite affected commits, clean up remote repositories, and reduce the risk of exposing credentials or confidential information.

# 🗁 Why Remove Sensitive Files from Git History?

Sensitive information can accidentally enter a repository through:

* `.env` files containing application credentials.
* Private keys and certificates.
* API keys and access tokens.
* Database connection strings.
* Password files.
* Configuration files containing internal infrastructure details.
* Backup archives containing confidential information.
* Proprietary documents or customer data.

Deleting a file in a new commit does not remove its earlier versions from Git history.

For example:

```text
Commit A: Add application source code
Commit B: Add .env file containing credentials
Commit C: Delete .env file
```

Although the file is absent from the latest working tree, it remains available in Commit B.

# 🗁 Understand Git History and Sensitive Data

Git stores repository history as a graph of commits. Each commit references a tree representing the tracked files at that point in time.

Removing a file from the latest commit does not automatically remove the file from earlier commit trees.

```mermaid
flowchart TD
    A["Commit A: Application source"] --> B["Commit B: Sensitive .env added"]
    B --> C["Commit C: .env deleted"]
    C --> D["Current working tree"]
    B -. "Sensitive content remains reachable" .-> E["Earlier Git object"]
```

The objective is to rewrite the affected history so that the sensitive file is no longer present in the rewritten commits.

# 🗁 First Response: Revoke Exposed Credentials

If a secret has been committed or pushed, treat it as compromised.

Removing it from Git history does not invalidate the credential itself.

Take these steps first:

1. Revoke exposed API keys, tokens, passwords, and credentials.
2. Rotate database passwords and application secrets.
3. Replace exposed private keys and certificates.
4. Review access logs for suspicious activity.
5. Update applications and deployment environments with replacement credentials.
6. Identify all repositories, branches, tags, forks, and clones containing the exposed information.

Credential rotation should happen before history cleanup because an exposed secret may already have been copied or accessed.

# 🗁 Inspect the Repository

Before modifying repository history, inspect the current state.

Check the working directory:

```bash
git status
```

Inspect recent commits:

```bash
git log --oneline --decorate -10
```

Search for the sensitive file in the latest commit:

```bash
git ls-tree -r --name-only HEAD
```

Search repository history for a particular filename:

```bash
git log --all --full-history --name-status -- .env
```

Inspect all references:

```bash
git branch -a
git tag
```

Check configured remotes:

```bash
git remote -v
```

These commands help identify where the file appears and which repository references may need cleanup.

# 🗁 Prevent Future Sensitive File Commits

Before cleaning history, configure Git to ignore sensitive files.

Open or create `.gitignore`:

```gitignore
# Environment variables
.env
.env.*
!.env.example

# Private keys and certificates
*.pem
*.key
*.p12
*.pfx

# Credentials
credentials.json
secrets.json

# Local configuration
config.local.json

# Backup files
*.backup
*.bak
```

The patterns should match the actual files and formats used by the project. Avoid broad patterns that unintentionally exclude required application files.

Add a safe example environment file:

```dotenv
APP_ENV=development
APP_PORT=3000
DATABASE_HOST=localhost
DATABASE_NAME=example_db
DATABASE_USER=example_user
DATABASE_PASSWORD=replace_with_local_secret
```

The example must contain placeholders rather than real credentials.

**Important:** `.gitignore` prevents matching untracked files from being added automatically. It does not remove files that are already tracked or committed.

# 🗁 Remove a Sensitive File from the Latest Commit

If the file was added only to the latest commit and has not been pushed, you may be able to remove it by amending that commit.

Remove it from Git tracking while retaining the local file:

```bash
git rm --cached .env
```

Add it to `.gitignore`:

```bash
echo ".env" >> .gitignore
```

Stage the ignore rule:

```bash
git add .gitignore
```

Amend the latest commit:

```bash
git commit --amend
```

Verify the latest commit:

```bash
git show --stat HEAD
```

This approach is appropriate only when the sensitive file exists in the commit being amended and does not need to be removed from earlier commits.

If the file exists in multiple commits, use a history-rewriting method.

# 🗁 Method 1: Remove Files with git-filter-repo

`git-filter-repo` is a modern tool for rewriting Git history. It can remove files, paths, or content from historical commits.

It is generally preferable to older history-filtering approaches because it is designed for efficient and controlled repository history rewriting.

# 🗁 Install git-filter-repo

On Ubuntu or Debian, install the package when available:

```bash
sudo apt update
sudo apt install git-filter-repo
```

Alternatively, install it through Python:

```bash
python3 -m pip install --user git-filter-repo
```

Check the installation:

```bash
git filter-repo --version
```

If the command is not found, ensure the installation directory is included in your `PATH`.

# 🗁 Create a Backup Clone

History rewriting is destructive to the existing commit graph. Work with a fresh clone and preserve a separate backup.

Clone the repository:

```bash
git clone https://github.com/USERNAME/PROJECT.git project-cleanup
```

Enter the directory:

```bash
cd project-cleanup
```

Create a backup bundle:

```bash
git bundle create ../project-before-cleanup.bundle --all
```

Verify the bundle:

```bash
git bundle verify ../project-before-cleanup.bundle
```

A bundle preserves Git objects reachable from the included references. Keep it private because it may contain the sensitive information being removed.

For additional protection, maintain an independent backup of any required working files.

# 🗁 Remove a Specific File from All History

To remove `.env` from every commit in the repository:

```bash
git filter-repo --path .env --invert-paths
```

The options mean:

* `--path .env` selects the specified path.
* `--invert-paths` excludes that path from the rewritten history.

To remove a file from a particular directory:

```bash
git filter-repo --path config/production.env --invert-paths
```

To remove multiple sensitive files:

```bash
git filter-repo \
  --path .env \
  --path config/production.env \
  --path credentials.json \
  --invert-paths
```

Git rewrites affected commits so that the specified paths are removed from the resulting history.

# 🗁 Remove a File That Was Renamed

If a sensitive file was renamed during its history, include every historical path.

For example, if `.env` was later renamed to `config/production.env`:

```bash
git filter-repo \
  --path .env \
  --path config/production.env \
  --invert-paths
```

Use the historical path information from Git logs to identify all relevant names.

Inspect file history before rewriting:

```bash
git log --all --full-history --name-status -- .env
```

A path that existed under multiple names must be accounted for explicitly.

# 🗁 Verify the Rewritten History

After filtering, search the repository history again:

```bash
git log --all --full-history --name-status -- .env
```

Inspect the tracked files in the current commit:

```bash
git ls-tree -r --name-only HEAD
```

Search all reachable commit trees for the sensitive filename:

```bash
git rev-list --objects --all | grep -F '.env'
```

No output from these checks is expected when the selected path has been removed from all relevant reachable history.

Also inspect the resulting commit graph:

```bash
git log --oneline --all --decorate
```

Review the project and run relevant tests to ensure the rewritten repository remains usable.

# 🗁 Method 2: Replace Sensitive Text Across History

Sometimes the sensitive information is embedded inside a file that must remain in the repository.

For example:

```javascript
const API_KEY = "EXPOSED_SECRET_VALUE";
```

In this situation, remove or replace the secret value rather than deleting the entire file.

Create a replacement expressions file:

```text
EXPOSED_SECRET_VALUE==>REDACTED_SECRET
```

Save it as `replacements.txt`.

Run:

```bash
git filter-repo --replace-text replacements.txt
```

This rewrites historical file contents where the specified text occurs.

The replacement file may itself contain sensitive information. Keep it outside the repository or securely manage it, and remove it when no longer needed.

Verify that the exposed value is absent from reachable history:

```bash
git log --all -S'EXPOSED_SECRET_VALUE' --oneline
```

For more complex content, `git filter-repo` also supports replacement rules using regular expressions and glob patterns. Consult its documentation for the exact replacement syntax before applying complex transformations.

# 🗁 Method 3: Remove a Sensitive Directory

To remove an entire directory from repository history:

```bash
git filter-repo \
  --path private/ \
  --invert-paths
```

For example, remove an accidentally committed backup directory:

```bash
git filter-repo \
  --path backups/ \
  --invert-paths
```

To remove multiple directories:

```bash
git filter-repo \
  --path private/ \
  --path backups/ \
  --invert-paths
```

Always verify that the selected directories do not contain required application source files.

# 🗁 Method 4: Use BFG Repo-Cleaner

BFG Repo-Cleaner is another tool for cleaning sensitive files and large unwanted objects from Git history.

It is designed to simplify common repository cleanup operations.

Download and install BFG according to its official documentation.

Create a mirror clone:

```bash
git clone --mirror https://github.com/USERNAME/PROJECT.git
```

Enter the mirror repository:

```bash
cd PROJECT.git
```

Remove a sensitive file:

```bash
bfg --delete-files .env
```

Remove files matching a pattern:

```bash
bfg --delete-files '*.pem'
```

BFG operates on repository history and rewrites affected commits.

After the operation, clean up repository references and unreachable objects:

```bash
git reflog expire --expire=now --all
git gc --prune=now --aggressive
```

Verify the repository and review the rewritten history before pushing changes.

BFG and `git-filter-repo` are alternative cleanup approaches. Do not run both indiscriminately on the same repository without a clear migration and verification plan.

# 🗁 Push the Rewritten History to the Remote Repository

After local history cleanup, the remote repository may still contain the original commits.

First, inspect the remote configuration:

```bash
git remote -v
```

A fresh clone may have had its `origin` remote removed by `git-filter-repo` as a safety measure. If necessary, restore it:

```bash
git remote add origin https://github.com/USERNAME/PROJECT.git
```

Confirm the branch name:

```bash
git branch --show-current
```

Inspect all local branches and tags:

```bash
git branch --all
git tag
```

After confirming that the rewritten repository contains the intended branches and tags, update the remote references.

For a coordinated cleanup where the repository owner has approved replacing remote history:

```bash
git push --force --all origin
git push --force --tags origin
```

These commands can overwrite remote branch and tag references. They should be used only as part of a coordinated history-replacement operation.

Do not blindly force-push every reference. Review protected branches, release tags, and other references individually. If remote branches have changed since the cleanup clone was created, reconcile those changes before replacing them.

# 🗁 Why Force Push Is Required

Rewriting Git history creates new commit hashes.

Even if the file contents in the final working tree are unchanged, rewritten commits have different identities because their trees or parent commits have changed.

Consequently, the rewritten branch history no longer matches the original remote history.

A normal push may be rejected as a non-fast-forward update.

For an individual branch, a coordinated update can use:

```bash
git push --force-with-lease origin main
```

For a complete repository cleanup involving all branches, tags, and other references, carefully planned reference replacement may require force updates.

`--force-with-lease` is preferable when updating an individual branch because it checks the expected remote state. It is not a substitute for reviewing every affected reference.

# 🗁 Coordinate with Collaborators

History rewriting affects everyone who has cloned or fetched the original repository.

After cleanup:

1. Notify all collaborators that repository history has changed.
2. Ask them to stop pushing to affected branches temporarily.
3. Identify any local work based on the old history.
4. Have collaborators create fresh clones where practical.
5. If they need to preserve unpushed work, help them transfer it carefully onto the rewritten history.
6. Verify that no old branch or tag is reintroduced.

A fresh clone is often the simplest way to avoid accidentally restoring old commits.

Avoid merging old branches into the rewritten repository because that can reintroduce the removed content.

# 🗁 Clean Up Local References and Unreachable Objects

After rewriting history, old objects may remain in local reflogs, indexes, or unreachable object storage.

For a repository that has been fully reviewed and backed up, expire reflogs:

```bash
git reflog expire --expire=now --all
```

Run garbage collection:

```bash
git gc --prune=now
```

For a more aggressive cleanup:

```bash
git gc --prune=now --aggressive
```

These operations remove unreachable objects when Git determines they are eligible for pruning.

**Important:** Do not delete backups or recovery references until the cleanup has been verified. A backup bundle or old clone may still contain the sensitive data.

# 🗁 Remove Sensitive Data from Git Hosting Platforms

A successful force push does not guarantee that all copies of sensitive data have disappeared from a hosting platform.

Additional copies may exist in:

* Pull request references.
* Cached commit pages.
* Forks.
* Archived repositories.
* Release assets.
* GitHub Actions logs.
* CI/CD artifacts.
* Package registries.
* Deployment logs.
* External clones and mirrors.

For GitHub repositories, coordinate with repository administrators and consult GitHub's sensitive-data removal guidance when cached views, pull request references, or other hosted copies need attention.

For other hosting platforms, follow their respective repository cleanup and support procedures.

Private forks and external clones may require separate cleanup. A repository owner cannot automatically rewrite copies held by independent users.

# 🗁 Verify the Final Repository

Perform a final inspection after local and remote cleanup.

Check the working tree:

```bash
git status
```

Inspect branches:

```bash
git branch -a
```

Inspect tags:

```bash
git tag
```

Search reachable history for the removed path:

```bash
git rev-list --objects --all | grep -F '.env'
```

Search commit history for a known exposed value:

```bash
git log --all -S'EXPOSED_SECRET_VALUE' --oneline
```

Check that the sensitive file is ignored:

```bash
git check-ignore -v .env
```

Inspect the final commit history:

```bash
git log --oneline --graph --decorate --all
```

Run application tests and confirm that required configuration is supplied through secure environment variables or a secrets-management system.

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Sensitive file still appears in history | A historical path or rename was missed | Identify all historical paths and repeat the cleanup in a fresh working clone |
| File appears after a new push | An old branch or tag reintroduced previous commits | Audit references and prevent old history from being merged |
| `git push` is rejected | Rewritten history is not a fast-forward update | Coordinate a deliberate remote reference replacement |
| `git-filter-repo` removes the remote | Safety behavior after history rewriting | Verify the repository and restore the remote configuration if appropriate |
| Collaborator reintroduces old commits | Local clone still uses original history | Coordinate fresh clones or carefully transfer unpushed work |
| Secret remains accessible on hosting platform | Cached views, pull requests, forks, or other references retain copies | Follow the hosting provider's sensitive-data removal process |
| `.gitignore` does not prevent the commit | The file is already tracked | Remove it from tracking and rewrite history if necessary |
| Exposed credential still works | Git cleanup does not revoke credentials | Revoke and rotate the credential immediately |
| Repository cleanup removes required files | Incorrect path selection | Restore from backup and repeat with verified path filters |

# 🗁 Best Practices

* Never commit production credentials or private keys.
* Use `.gitignore` to prevent accidental tracking of local secrets.
* Keep safe example configuration files in the repository.
* Store credentials in environment variables or a dedicated secrets manager.
* Revoke and rotate exposed credentials immediately.
* Use `git-filter-repo` for controlled history rewriting.
* Create a private backup before modifying repository history.
* Audit branches, tags, and other references.
* Coordinate remote history replacement with repository collaborators.
* Review hosting-platform caches, forks, pull requests, and CI/CD artifacts.
* Verify the rewritten history before deleting backups.
* Never assume that deleting a file from the latest commit removes it from Git history.

# 🗁 Useful Commands Reference

| Command | Description |
|---|---|
| `git status` | Inspect working-tree status |
| `git log --all --full-history --name-status -- .env` | Inspect historical changes to a file |
| `git ls-tree -r --name-only HEAD` | List files in the current commit |
| `git rm --cached .env` | Remove a file from Git tracking while retaining the local copy |
| `git filter-repo --path .env --invert-paths` | Remove a file from repository history |
| `git filter-repo --replace-text replacements.txt` | Replace matching text in historical content |
| `git filter-repo --path private/ --invert-paths` | Remove a directory from history |
| `git reflog expire --expire=now --all` | Expire reflog entries |
| `git gc --prune=now` | Prune eligible unreachable objects |
| `git push --force-with-lease origin main` | Update a rewritten branch with a lease check |
| `git rev-list --objects --all` | List objects reachable from repository references |
| `git check-ignore -v .env` | Identify the ignore rule matching a file |

# 🗁 Practical Checklist

Before cleanup:

* [ ] Identify the sensitive file or exposed content.
* [ ] Revoke and rotate exposed credentials.
* [ ] Inspect affected commits, branches, and tags.
* [ ] Create a private backup.
* [ ] Select an appropriate history-rewriting method.
* [ ] Coordinate with repository collaborators.

During cleanup:

* [ ] Remove the sensitive file or replace the exposed content.
* [ ] Account for historical file paths and renames.
* [ ] Add appropriate `.gitignore` rules.
* [ ] Inspect the rewritten commit history.
* [ ] Review all affected branches and tags.

After cleanup:

* [ ] Verify the sensitive content is absent from reachable history.
* [ ] Update remote references through a coordinated process.
* [ ] Address hosting-platform caches, forks, and pull requests.
* [ ] Coordinate collaborator repository updates.
* [ ] Verify application functionality and tests.
* [ ] Retain backups securely until cleanup is confirmed.
* [ ] Confirm exposed credentials have been invalidated.

# 🗁 Summary

Deleting a sensitive file from the latest commit does not remove it from previous Git commits. Proper cleanup requires rewriting affected history and reviewing all relevant repository references.

`git-filter-repo` is a practical choice for removing files or replacing sensitive content throughout Git history. After rewriting, coordinate remote reference updates, collaborator recovery, and hosting-platform cleanup.

Most importantly, **history rewriting does not revoke exposed credentials. Rotate secrets first, then remove their historical copies and verify the cleanup across every relevant repository location.**
