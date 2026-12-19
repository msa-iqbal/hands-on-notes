# Git Remote Not Found

A Git remote not-found error occurs when Git cannot locate or access the remote repository specified by the configured remote URL.

A common error looks like:

```text
fatal: repository 'https://github.com/username/project.git/' not found
```

Another example:

```text
ERROR: Repository not found.
fatal: Could not read from remote repository.
```

This problem can occur during:

* `git clone`
* `git fetch`
* `git pull`
* `git push`
* `git ls-remote`

Common causes include:

* Incorrect remote URL.
* Misspelled repository owner or name.
* Repository renamed or deleted.
* Repository transferred to another organization.
* Incorrect SSH or HTTPS URL format.
* Private repository inaccessible to the authenticated account.
* Missing repository permissions.
* Incorrect SSH account or identity.
* Remote configuration pointing to an obsolete repository.
* Organization or hosting-platform access restrictions.

A not-found message does not always mean that the repository has been deleted. Some hosting platforms deliberately return a not-found response for private repositories that the authenticated user cannot access.

# 🗁 Understand Git Remotes

A Git remote is a named reference to another repository.

The default remote created by many clone operations is named `origin`.

Inspect configured remotes:

```bash
git remote
```

Display remote URLs:

```bash
git remote -v
```

Example:

```text
origin  https://github.com/example/project.git (fetch)
origin  https://github.com/example/project.git (push)
```

A repository can have multiple remotes:

```text
origin    https://github.com/example/project.git
upstream  https://github.com/company/project.git
```

Each remote can point to a different repository.

# 🗁 Identify the Error Context

First determine which Git operation is failing.

| Operation | What to investigate |
|---|---|
| `git clone` | Repository URL, repository existence, account access |
| `git fetch` | Existing remote URL, repository availability, authentication |
| `git pull` | Remote configuration and upstream branch |
| `git push` | Push URL, repository access, account permissions |
| `git ls-remote` | Remote URL, authentication, repository visibility |

Record the complete error message before changing the configuration.

# 🗁 Inspect the Remote URL

Run:

```bash
git remote -v
```

Check the following:

* Repository hosting domain.
* Repository owner or organization.
* Repository name.
* URL spelling and capitalization.
* HTTPS or SSH transport format.
* Whether the URL points to the intended repository.

For a closer inspection:

```bash
git remote get-url origin
```

If the remote does not exist, Git may report:

```text
error: No such remote 'origin'
```

In that case, inspect the complete remote list:

```bash
git remote
```

# 🗁 Verify the Repository URL

Open the repository URL in a web browser.

For example:

```text
https://github.com/username/project
```

Verify that:

* The hosting platform is reachable.
* The repository URL is correct.
* The repository has not been renamed.
* The repository has not been transferred.
* The repository is accessible using the intended account.

If the repository is private, make sure the browser is signed in with an account that has access.

# 🗁 Fix an Incorrect Remote URL

If the configured URL is incorrect, replace it with the correct one.

For HTTPS:

```bash
git remote set-url origin https://github.com/username/project.git
```

For SSH:

```bash
git remote set-url origin git@github.com:username/project.git
```

Verify the change:

```bash
git remote -v
```

Test remote access:

```bash
git ls-remote origin
```

Use the actual repository URL provided by the hosting platform.

# 🗁 Add a Missing Remote

If the repository has no configured remote, add one.

```bash
git remote add origin https://github.com/username/project.git
```

Verify:

```bash
git remote -v
```

Then retrieve remote references:

```bash
git fetch origin
```

A remote name is simply a local alias. It does not create a repository on the hosting platform.

# 🗁 Fix an Incorrect Repository Owner or Name

A remote URL may contain the wrong account, organization, or repository name.

Incorrect example:

```text
https://github.com/user/project-api.git
```

Actual repository:

```text
https://github.com/company/project-api.git
```

Update the URL:

```bash
git remote set-url origin https://github.com/company/project-api.git
```

Check the result:

```bash
git remote -v
```

Repository names and owner names must match the actual hosting-platform URL.

# 🗁 Fix a Renamed Repository

Repositories may be renamed without losing their Git history.

For example:

```text
old-project
```

may become:

```text
new-project
```

The previous remote URL may stop working or redirect depending on the hosting platform.

Update the remote:

```bash
git remote set-url origin https://github.com/username/new-project.git
```

Verify access:

```bash
git ls-remote origin
```

Also update repository references in:

* CI/CD workflows.
* Deployment scripts.
* Documentation.
* Submodule configuration.
* Developer environment configuration.
* Other automation tools.

Do not rely indefinitely on hosting-platform redirects.

# 🗁 Fix a Transferred Repository

A repository may be transferred from one user or organization to another.

For example:

```text
https://github.com/personal/project.git
```

may become:

```text
https://github.com/company/project.git
```

Update the remote:

```bash
git remote set-url origin https://github.com/company/project.git
```

Verify that the authenticated account has access to the new organization.

Then test:

```bash
git fetch origin
```

If the repository uses organization-specific authentication policies, complete the required authorization.

# 🗁 Fix HTTPS and SSH URL Mismatch

A repository may be configured with HTTPS while the developer expects SSH authentication, or vice versa.

HTTPS example:

```bash
git remote set-url origin https://github.com/username/project.git
```

SSH example:

```bash
git remote set-url origin git@github.com:username/project.git
```

Inspect the configured URL:

```bash
git remote get-url origin
```

Test the selected authentication method.

For HTTPS:

```bash
git ls-remote origin
```

For SSH:

```bash
ssh -T git@github.com
```

Successful SSH authentication confirms the account identity but does not independently prove that the account has access to a particular repository.

# 🗁 Fix Private Repository Access

Private repositories may return a not-found error when the authenticated account lacks permission.

Check:

* Whether the repository is private.
* Whether the correct account is being used.
* Whether the account is a repository collaborator or organization member.
* Whether repository access has been granted.
* Whether organization policies restrict access.
* Whether single sign-on authorization is required.

Test remote access:

```bash
git ls-remote origin
```

If access is denied, request the necessary repository permissions from its owner or organization administrator.

# 🗁 Fix Authentication-Related Not-Found Errors

Some hosting platforms intentionally avoid revealing the existence of private repositories to unauthorized users.

Consequently, an incorrect or unauthorized credential may appear as a repository-not-found error.

For HTTPS, inspect the credential helper:

```bash
git config --show-origin --get-all credential.helper
```

Verify that the intended account and valid token are being used.

For SSH, test the account identity:

```bash
ssh -T git@github.com
```

Inspect the remote URL:

```bash
git remote -v
```

If SSH authentication succeeds but repository access fails, investigate repository permissions and the remote path.

# 🗁 Fix Incorrect Push URL

Git supports separate fetch and push URLs.

Inspect both:

```bash
git remote -v
```

Example:

```text
origin  https://github.com/company/project.git (fetch)
origin  https://github.com/old-user/project.git (push)
```

This configuration may cause fetching to work while pushing fails.

Inspect the push URL:

```bash
git remote get-url --push origin
```

Correct it:

```bash
git remote set-url --push origin https://github.com/company/project.git
```

Verify:

```bash
git remote -v
```

If separate URLs are unnecessary, configure the intended repository URL consistently.

# 🗁 Fix Missing Upstream Remote

A fork-based workflow commonly uses two remotes:

* `origin` points to the developer's fork.
* `upstream` points to the original repository.

Inspect:

```bash
git remote -v
```

If `upstream` is missing, add it:

```bash
git remote add upstream https://github.com/original-owner/project.git
```

Verify:

```bash
git remote -v
```

Fetch the original repository:

```bash
git fetch upstream
```

If the upstream repository has moved, replace its URL:

```bash
git remote set-url upstream https://github.com/new-owner/project.git
```

# 🗁 Fix a Missing Remote Repository on the Hosting Platform

A local Git repository does not automatically have a corresponding remote repository.

If the intended remote repository does not exist:

1. Open the Git hosting platform.
2. Create a repository under the intended account or organization.
3. Choose the appropriate visibility.
4. Copy the repository's HTTPS or SSH URL.
5. Add it as a remote.

Example:

```bash
git remote add origin https://github.com/username/project.git
```

If `origin` already exists, update it instead:

```bash
git remote set-url origin https://github.com/username/project.git
```

Before pushing, inspect the current branch:

```bash
git branch --show-current
```

Push the intended branch:

```bash
git push -u origin main
```

Use the actual local branch name if it is not `main`.

# 🗁 Fix Repository Access in CI/CD

CI/CD pipelines may report a repository-not-found error when accessing a private repository.

Common causes include:

* Incorrect repository URL.
* Missing checkout credentials.
* Token without repository access.
* Organization policy restrictions.
* Missing permissions for a workflow token.
* Secrets unavailable to fork-triggered workflows.
* Incorrect submodule credentials.

For GitHub Actions, an example checkout step for the current repository is:

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v4
    with:
      fetch-depth: 0
```

For a private external repository, configure an appropriate credential explicitly:

```yaml
steps:
  - name: Checkout private repository
    uses: actions/checkout@v4
    with:
      repository: organization/private-project
      token: ${{ secrets.REPOSITORY_TOKEN }}
      path: private-project
```

Ensure that the token has the minimum required access.

Do not print the token or embed it in a repository URL.

For private submodules, verify that the pipeline identity has access to every referenced repository.

# 🗁 Fix Git Submodule Remote Not Found

A repository may clone successfully while a submodule fails.

Inspect submodule configuration:

```bash
cat .gitmodules
```

Example:

```ini
[submodule "shared-library"]
    path = shared-library
    url = https://github.com/company/shared-library.git
```

Check whether:

* The submodule URL is correct.
* The repository still exists.
* The current account has access.
* The submodule repository was transferred or renamed.

Initialize and update submodules:

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

If the submodule URL is incorrect, update `.gitmodules` and synchronize the configuration.

# 🗁 Fix Git LFS Remote Access Problems

Repositories using Git Large File Storage may have separate authentication or access requirements for large-file transfers.

Check whether Git LFS is installed:

```bash
git lfs version
```

Inspect tracked files:

```bash
git lfs ls-files
```

Pull LFS objects:

```bash
git lfs pull
```

If Git LFS reports repository or object-not-found errors, verify:

* The LFS endpoint configuration.
* The authenticated account.
* Repository access.
* LFS storage availability.
* Whether the referenced objects exist on the remote.

A successful normal Git fetch does not guarantee that all LFS objects are accessible.

# 🗁 Inspect Remote Configuration

Display all remote information:

```bash
git remote -v
```

Inspect detailed remote configuration:

```bash
git remote show origin
```

Inspect relevant configuration values:

```bash
git config --get-regexp '^remote\.'
```

Inspect the configuration file and its origin:

```bash
git config --list --show-origin
```

Look for:

* Incorrect fetch URLs.
* Incorrect push URLs.
* Obsolete remote names.
* Unexpected URL rewrite rules.
* Repository-specific overrides.
* Incorrect branch tracking configuration.

# 🗁 Inspect URL Rewrite Rules

Git supports URL rewriting through `insteadOf` and `pushInsteadOf`.

These rules can silently transform a configured remote URL.

Inspect them:

```bash
git config --show-origin --get-regexp 'url\..*'
```

Example configuration:

```ini
[url "git@github.com:"]
    insteadOf = https://github.com/
```

This rule converts matching HTTPS URLs into SSH URLs.

If an unexpected rewrite points to an incorrect host or account, update or remove the relevant configuration.

Remove a specific rewrite rule using its exact configuration key:

```bash
git config --global --unset-all url."git@github.com:".insteadOf
```

Only remove a rule after confirming that it is incorrect and identifying its configuration scope.

# 🗁 Diagnose Remote Not Found

```mermaid
flowchart TD
    A["Remote Not Found"] --> B["Inspect git remote -v"]
    B --> C{"Remote URL Correct?"}
    C -->|No| D["Correct Remote URL"]
    C -->|Yes| E["Check Repository Existence"]
    E --> F{"Repository Exists?"}
    F -->|No| G["Create or Locate Repository"]
    F -->|Yes| H["Check Authentication"]
    H --> I{"Authenticated Account Correct?"}
    I -->|No| J["Fix HTTPS Credentials or SSH Identity"]
    I -->|Yes| K["Check Repository Permissions"]
    K --> L{"Access Granted?"}
    L -->|No| M["Request Repository Access"]
    L -->|Yes| N["Inspect Fetch and Push URLs"]
    D --> O["Run git ls-remote origin"]
    G --> O
    J --> O
    M --> O
    N --> O
    O --> P["Verify Remote Operation"]
```

# 🗁 Common Mistakes

Avoid these troubleshooting mistakes:

* Assuming every not-found error means the repository was deleted.
* Ignoring a misspelled organization or repository name.
* Using an outdated URL after a repository transfer.
* Confusing authentication failure with missing repository permissions.
* Updating the fetch URL but leaving an incorrect push URL.
* Assuming a successful SSH connection guarantees repository access.
* Forgetting to configure the upstream remote in a fork workflow.
* Ignoring private submodule access requirements.
* Assuming normal Git access guarantees Git LFS access.
* Overlooking Git URL rewrite rules.
* Creating a duplicate remote repository before checking whether the original exists.
* Replacing remote configuration without recording its previous value.

# 🗁 Best Practices

* Use the canonical repository URL provided by the hosting platform.
* Verify repository ownership and visibility before troubleshooting credentials.
* Keep fetch and push URLs consistent unless separate destinations are intentional.
* Review remote configuration after repository transfers or renames.
* Use descriptive remote names for fork-based workflows.
* Keep CI/CD repository credentials in secure secret storage.
* Grant the minimum repository permissions required.
* Validate private submodule access separately.
* Check Git LFS access when large-file operations fail.
* Avoid embedding credentials in remote URLs.
* Document important remote configuration changes.
* Test remote access with `git ls-remote` before performing more complex operations.

# 🗁 Verification Checklist

After resolving the problem, verify:

* [ ] The repository exists on the intended hosting platform.
* [ ] The repository owner or organization is correct.
* [ ] The repository name is correct.
* [ ] The configured remote URL is valid.
* [ ] HTTPS or SSH is configured as intended.
* [ ] The authenticated account is correct.
* [ ] Private repository access is granted.
* [ ] Fetch and push URLs point to the intended destinations.
* [ ] No obsolete URL rewrite rule is interfering.
* [ ] Required upstream remotes are configured.
* [ ] Submodule URLs and permissions are correct.
* [ ] Git LFS access works when applicable.
* [ ] CI/CD credentials have the required access.
* [ ] `git ls-remote origin` returns remote references.
* [ ] Fetch, pull, or push succeeds as appropriate.

# 🗁 Summary

A Git remote-not-found error means Git cannot locate or access the repository specified by its remote configuration.

The most reliable troubleshooting process is:

1. Inspect the remote URL.
2. Verify the repository owner and name.
3. Confirm that the repository exists.
4. Check whether it has been renamed or transferred.
5. Verify HTTPS or SSH authentication.
6. Confirm private repository permissions.
7. Inspect separate fetch and push URLs.
8. Check submodules, Git LFS, and CI/CD access when relevant.
9. Test the remote with `git ls-remote`.

Always distinguish an incorrect repository address from an authentication or authorization problem. That distinction prevents unnecessary credential changes and helps identify the actual cause.
