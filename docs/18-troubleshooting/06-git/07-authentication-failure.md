# Git Authentication Failure

Git authentication failure occurs when Git cannot verify the identity of a user attempting to access a remote repository.

Authentication is required for operations such as:

* Cloning private repositories.
* Fetching from restricted repositories.
* Pulling private project updates.
* Pushing commits to remote repositories.
* Accessing organization repositories.
* Interacting with Git hosting platforms through HTTPS or SSH.

Common causes include:

* Incorrect username or password.
* Using an account password instead of a personal access token.
* Expired or revoked access tokens.
* Incorrect SSH key configuration.
* SSH keys not registered with the Git hosting account.
* Missing repository permissions.
* Incorrect credential-helper configuration.
* Cached credentials belonging to another account.
* Organization security policies or single sign-on requirements.

Authentication and authorization are different concepts:

* **Authentication** verifies who the user is.
* **Authorization** determines what the authenticated user is allowed to do.

A successful authentication does not automatically guarantee permission to access every repository or perform every operation.

# 🗁 Understand Git Authentication Methods

Git commonly accesses remote repositories through two transport methods.

| Method | Typical remote URL | Authentication |
|---|---|---|
| HTTPS | `https://github.com/user/repo.git` | Personal access token or credential manager |
| SSH | `git@github.com:user/repo.git` | SSH private key and public-key registration |

# 🗁 Understand HTTPS Authentication

HTTPS authentication uses a remote URL beginning with `https://`.

Example:

```bash
git clone https://github.com/username/repository.git
```

When authentication is required, Git may request credentials or use a configured credential helper.

Most major Git hosting platforms do not accept ordinary account passwords for Git operations over HTTPS. They generally require a personal access token or an approved authentication flow.

# 🗁 Understand SSH Authentication

SSH authentication uses a public-private key pair.

Example:

```bash
git clone git@github.com:username/repository.git
```

The private key remains on the local machine, while the corresponding public key is registered with the Git hosting account.

The SSH client proves possession of the private key without transmitting it to the server.

# 🗁 Identify the Authentication Error

Different authentication problems produce different messages.

| Error message | Possible cause |
|---|---|
| `Authentication failed` | Invalid or expired credentials |
| `Permission denied (publickey)` | SSH key authentication failed |
| `Invalid username or password` | Incorrect HTTPS credentials |
| `Support for password authentication was removed` | Account password used instead of a supported token |
| `Repository not found` | Incorrect URL, inaccessible private repository, or insufficient access |
| `Could not read from remote repository` | SSH or repository access problem |
| `HTTP 403` | Access denied, insufficient permissions, or policy restriction |
| `HTTP 401` | Missing or invalid authentication credentials |

Always inspect the complete error output because similar messages can have different underlying causes.

# 🗁 Inspect the Remote Repository URL

Start by checking the configured remote.

```bash
git remote -v
```

Example:

```text
origin  https://github.com/username/project.git (fetch)
origin  https://github.com/username/project.git (push)
```

Check that:

* The hosting platform is correct.
* The repository owner is correct.
* The repository name is correct.
* The transport method is intended.
* The URL does not contain obsolete or embedded credentials.

To inspect the origin URL:

```bash
git remote get-url origin
```

To change the remote URL to HTTPS:

```bash
git remote set-url origin https://github.com/username/project.git
```

To change it to SSH:

```bash
git remote set-url origin git@github.com:username/project.git
```

Use the actual repository URL provided by the hosting platform.

# 🗁 Fix HTTPS Authentication Failure

HTTPS authentication problems commonly result from incorrect credentials, expired tokens, or cached credentials.

# 🗁 Step 1: Verify the Account

Open the Git hosting platform and verify that you can sign in using the intended account.

Confirm that the account has access to the repository.

# 🗁 Step 2: Check Personal Access Token Requirements

If the hosting platform requires a personal access token, create or obtain an appropriate token through its official account settings.

Check the token's:

* Expiration date.
* Repository access scope.
* Organization access.
* Required permissions.
* Single sign-on authorization, if applicable.

Use the minimum permissions required for the operation.

# 🗁 Step 3: Retry the Git Operation

Run the operation again:

```bash
git fetch origin
```

If Git requests credentials, enter the appropriate username and token according to the hosting platform's authentication requirements.

Do not place the token directly in the command-line URL.

# 🗁 Step 4: Verify Authentication

```bash
git ls-remote origin
```

This attempts to list remote references.

If authentication and repository access are successful, Git returns the available references.

# 🗁 Fix Cached HTTPS Credentials

Git may reuse previously stored credentials even after a token has expired or been replaced.

Inspect the configured credential helper:

```bash
git config --show-origin --get-all credential.helper
```

Common credential helpers include:

* Git Credential Manager.
* Operating-system credential stores.
* Git's in-memory credential cache.
* Git's plaintext credential store.

The correct method for removing an outdated credential depends on the configured helper.

# 🗁 Clear Credentials Using Git Credential Manager

If Git Credential Manager is installed, inspect its available commands:

```bash
git credential-manager --help
```

To erase a stored credential interactively through Git's credential protocol:

```bash
printf "protocol=https\nhost=github.com\n\n" | git credential reject
```

Replace `github.com` with the actual hosting domain.

This asks the configured credential helper to reject the matching credential.

The next authenticated operation should request or obtain valid credentials again.

# 🗁 Clear Credentials from an Operating-System Credential Store

On Windows, inspect Windows Credential Manager and remove the obsolete Git hosting credential.

On macOS, inspect Keychain Access and remove the relevant outdated internet password entry.

On Linux, inspect the configured secret service or credential manager.

Avoid deleting unrelated credentials or clearing the entire credential store unnecessarily.

# 🗁 Fix Personal Access Token Problems

A token may fail even when its value is correct.

Possible reasons include:

* Token expiration.
* Token revocation.
* Insufficient repository permissions.
* Incorrect organization authorization.
* Missing single sign-on approval.
* Repository restrictions.
* Incorrect token type.

Generate or obtain a replacement token through the official hosting platform.

Update the stored credential through the configured credential manager.

Then test:

```bash
git ls-remote origin
```

# 🗁 Fix SSH Authentication Failure

SSH authentication failures often produce:

```text
Permission denied (publickey).
fatal: Could not read from remote repository.
```

This means the SSH server did not accept an available authentication key.

# 🗁 Step 1: Check Whether SSH Keys Exist

```bash
ls -la ~/.ssh
```

Common key pairs include:

```text
id_ed25519
id_ed25519.pub
id_rsa
id_rsa.pub
```

The private key does not have the `.pub` extension.

Never share or upload the private key.

# 🗁 Step 2: Generate an SSH Key

If no suitable key exists, generate an Ed25519 key:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Follow the prompts.

You can use a passphrase to protect the private key.

The default key location is usually:

```text
~/.ssh/id_ed25519
```

For older systems that do not support Ed25519, an appropriate alternative may be required.

# 🗁 Step 3: Start the SSH Agent

On Linux and macOS:

```bash
eval "$(ssh-agent -s)"
```

Add the private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

On Windows, use the OpenSSH Authentication Agent service or an appropriate SSH agent.

# 🗁 Step 4: Add the Public Key to the Hosting Platform

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete public key.

Open the hosting platform's SSH key settings and add the public key to the intended account.

Never copy the private key:

```text
~/.ssh/id_ed25519
```

Only the public key should be registered.

# 🗁 Step 5: Test SSH Authentication

For GitHub:

```bash
ssh -T git@github.com
```

For GitLab:

```bash
ssh -T git@gitlab.com
```

For another provider, use its documented SSH hostname.

A successful GitHub authentication typically returns a message confirming that authentication succeeded while noting that shell access is not provided.

# 🗁 Step 6: Verify the SSH Remote URL

```bash
git remote -v
```

If the repository uses HTTPS but you intend to use SSH, update it:

```bash
git remote set-url origin git@github.com:username/project.git
```

Then test:

```bash
git ls-remote origin
```

# 🗁 Fix SSH Agent Key Problems

A private key may exist on disk but not be available to the SSH agent.

List loaded keys:

```bash
ssh-add -l
```

If no suitable key is loaded, add it:

```bash
ssh-add ~/.ssh/id_ed25519
```

To inspect SSH authentication details:

```bash
ssh -vT git@github.com
```

The verbose output can reveal:

* Which SSH configuration file is being read.
* Which identities are being offered.
* Whether the agent has available keys.
* Whether the server accepts or rejects an identity.

For more detailed diagnostics:

```bash
ssh -vvvT git@github.com
```

Avoid sharing verbose logs without reviewing them for sensitive information.

# 🗁 Configure SSH for Multiple Accounts

Developers may use separate Git hosting accounts for personal and workplace repositories.

Using the wrong key can cause authentication failures or connect to the wrong account.

Create or use separate SSH keys:

```bash
ssh-keygen -t ed25519 -C "personal@example.com" -f ~/.ssh/id_ed25519_personal
```

```bash
ssh-keygen -t ed25519 -C "work@example.com" -f ~/.ssh/id_ed25519_work
```

Configure SSH aliases in:

```text
~/.ssh/config
```

Example:

```sshconfig
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
```

Use the appropriate alias in the Git remote URL.

Personal repository:

```bash
git remote set-url origin git@github-personal:username/project.git
```

Work repository:

```bash
git remote set-url origin git@github-work:organization/project.git
```

Test the aliases:

```bash
ssh -T git@github-personal
ssh -T git@github-work
```

This allows the SSH client to select the intended key for each account.

# 🗁 Fix SSH Configuration Problems

An incorrect SSH configuration can cause Git to use the wrong identity or hostname.

Inspect the configuration:

```bash
cat ~/.ssh/config
```

Check permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/config
```

The private key should not be accessible to other local users.

The exact ownership and permission requirements can vary by operating system and SSH implementation.

# 🗁 Fix SSH Port 22 Connectivity Problems

Some networks block outbound SSH traffic on port 22.

Test connectivity:

```bash
ssh -T git@github.com
```

If the connection times out, the issue may be network-related rather than a key problem.

GitHub supports SSH connections through an alternative endpoint on port 443.

Example SSH configuration:

```sshconfig
Host github.com
    HostName ssh.github.com
    User git
    Port 443
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Test again:

```bash
ssh -T git@github.com
```

Use the equivalent documented endpoint if working with another hosting provider.

# 🗁 Fix Repository Permission Problems

Authentication may succeed while repository access still fails.

For example, SSH may return a successful authentication message, but pushing to a repository may return:

```text
ERROR: Permission to organization/project.git denied.
```

Check:

* Whether the authenticated account is correct.
* Whether the repository exists.
* Whether the account has repository access.
* Whether the account has write permission.
* Whether organization policies restrict access.
* Whether the SSH key is registered with the intended account.

For push access, the user generally needs an appropriate write permission.

Test remote access:

```bash
git ls-remote origin
```

If reading works but pushing fails, investigate write permissions and branch protection rules.

# 🗁 Fix Organization Single Sign-On Requirements

Organizations may require additional authorization for personal access tokens or SSH keys.

A credential may be valid for a personal repository but unauthorized for an organization repository.

Check the organization's security settings and the hosting provider's documentation.

Depending on the platform, you may need to:

* Authorize the personal access token for organization access.
* Approve an SSH key for single sign-on.
* Complete organization authentication.
* Request membership or repository access.

After authorization, retry:

```bash
git fetch origin
```

# 🗁 Fix Authentication in Git GUI Applications

Git GUI applications may use credentials separately from the terminal environment.

Examples include:

* Visual Studio Code.
* GitHub Desktop.
* GitKraken.
* Sourcetree.
* IDE-integrated Git clients.

If terminal Git works but a GUI application fails:

1. Check the account signed into the application.
2. Inspect its Git executable configuration.
3. Check whether it uses a separate credential helper.
4. Sign out and reconnect the intended account.
5. Remove obsolete credentials through the application or operating-system credential store.
6. Retry the operation.

Do not assume that terminal and GUI applications always use identical authentication configurations.

# 🗁 Inspect Git Credential Configuration

Inspect global and local credential settings:

```bash
git config --show-origin --get-regexp '^credential\.'
```

Inspect the active configuration:

```bash
git config --list --show-origin
```

Look for:

* Unexpected credential helpers.
* Incorrect credential usernames.
* Repository-specific credential settings.
* URL-specific authentication configuration.

Be careful when sharing configuration output because it may contain sensitive information.

# 🗁 Fix Incorrect Credential Username

A credential helper may store an outdated username for a hosting provider.

You can configure a username for a specific repository:

```bash
git config credential.username your-username
```

To remove that repository-specific setting:

```bash
git config --unset credential.username
```

The actual authentication flow depends on the credential helper and hosting platform.

# 🗁 Fix Authentication Using Git Credential Manager

Git Credential Manager provides an integrated authentication experience for supported hosting providers.

Check whether it is available:

```bash
git credential-manager --version
```

Inspect its help:

```bash
git credential-manager --help
```

Configure it as the credential helper if appropriate for the installed version:

```bash
git config --global credential.helper manager
```

The exact installation and configuration requirements depend on the operating system and Git Credential Manager version.

Use the provider's supported sign-in flow when available rather than manually storing long-lived credentials.

# 🗁 Fix Authentication in CI/CD Environments

CI/CD pipelines commonly authenticate using:

* Deploy keys.
* Personal access tokens.
* Repository access tokens.
* Application installation tokens.
* SSH private keys.
* Platform-provided job tokens.

Authentication failures in automation may occur because:

* A secret is missing.
* A token has expired.
* A secret name is incorrect.
* The token lacks required permissions.
* The pipeline is running in an unauthorized context.
* The secret is unavailable to a forked pull request.
* Organization policy blocks the token.

# 🗁 Verify Pipeline Secrets

Check that the required secret exists in the CI/CD platform.

For example, a workflow may reference:

```yaml
env:
  GH_TOKEN: ${{ secrets.GH_TOKEN }}
```

Verify that:

* The secret name matches exactly.
* The secret is available to the workflow.
* The token has the required permissions.
* The token is valid and has not expired.
* The workflow context is permitted to access it.

Never print token values in pipeline logs.

# 🗁 Configure Least-Privilege Permissions

Grant only the permissions required by the workflow.

For a GitHub Actions workflow that needs repository write access, an example permission declaration is:

```yaml
permissions:
  contents: write
```

Use the minimum permission required for the intended operation.

For a read-only workflow:

```yaml
permissions:
  contents: read
```

The correct permissions depend on the workflow and repository policies.

# 🗁 Test Authentication Without Exposing Credentials

Use:

```bash
git ls-remote origin
```

For SSH:

```bash
ssh -T git@github.com
```

For HTTPS, use the configured credential manager and a normal authenticated Git operation.

Avoid:

* Printing access tokens.
* Embedding tokens in remote URLs.
* Passing secrets as visible command-line arguments.
* Enabling shell tracing around secret-handling commands.
* Committing credentials to repository files.
* Sharing private keys in diagnostic reports.

# 🗁 Diagnose Authentication Failure

```mermaid
flowchart TD
    A["Git Authentication Failure"] --> B["Inspect Remote URL"]
    B --> C{"Transport Method"}
    C -->|HTTPS| D["Check Token and Credential Helper"]
    C -->|SSH| E["Check SSH Key and Agent"]
    D --> F{"Credentials Valid?"}
    E --> G{"Key Accepted?"}
    F -->|No| H["Refresh or Replace Credentials"]
    F -->|Yes| I["Check Repository Permissions"]
    G -->|No| J["Register or Load Correct SSH Key"]
    G -->|Yes| I
    H --> K["Retry Git Operation"]
    J --> K
    I --> L{"Access Authorized?"}
    L -->|No| M["Request Required Access"]
    L -->|Yes| K
    M --> K
    K --> N["Verify Remote Access"]
```

# 🗁 Common Mistakes

Avoid these authentication mistakes:

* Using an account password where a personal access token is required.
* Registering an SSH private key instead of its public key.
* Assuming an existing SSH key is automatically loaded into the agent.
* Using the wrong SSH identity for a multiple-account setup.
* Reusing expired or revoked tokens.
* Assuming successful authentication guarantees repository write access.
* Ignoring organization single sign-on requirements.
* Using an incorrect remote URL.
* Storing tokens directly in remote URLs.
* Printing credentials in terminal or CI/CD logs.
* Deleting all cached credentials instead of removing the relevant entry.
* Assuming Git GUI applications share terminal authentication state.
* Using tokens with excessive permissions.

# 🗁 Best Practices

* Prefer SSH keys or approved credential managers for developer authentication.
* Use personal access tokens with limited permissions when HTTPS authentication requires them.
* Protect private keys with suitable permissions and passphrases.
* Register only public SSH keys with hosting platforms.
* Use separate SSH identities for separate accounts.
* Keep tokens and keys out of source control.
* Rotate credentials when required.
* Revoke compromised or unnecessary credentials.
* Use short-lived credentials where supported.
* Apply least-privilege permissions in CI/CD.
* Use organization-approved authentication methods.
* Review credential-helper configuration periodically.
* Verify repository permissions separately from authentication.
* Avoid exposing credentials in diagnostic output.

# 🗁 Verification Checklist

After resolving an authentication failure, verify:

* [ ] The configured remote URL is correct.
* [ ] The intended Git hosting account is being used.
* [ ] The authentication method is supported.
* [ ] HTTPS credentials or SSH keys are valid.
* [ ] The correct SSH key is loaded when using SSH.
* [ ] The public key is registered with the intended account.
* [ ] The credential helper uses the correct credentials.
* [ ] Organization authorization requirements are satisfied.
* [ ] The account has the required repository permissions.
* [ ] The required read or write operation is authorized.
* [ ] No credentials are exposed in logs or repository files.
* [ ] `git ls-remote origin` works when remote read access is expected.
* [ ] Fetch, pull, or push succeeds as appropriate.

# 🗁 Summary

Git authentication failure occurs when Git cannot verify the identity of a user or obtain valid credentials for remote repository access.

A reliable troubleshooting process is:

1. Inspect the remote repository URL.
2. Identify whether HTTPS or SSH is being used.
3. Verify the intended account.
4. Check tokens, cached credentials, SSH keys, and agents.
5. Confirm organization authorization requirements.
6. Verify repository permissions.
7. Retry the operation.
8. Confirm remote access without exposing credentials.

The key principle is to distinguish authentication from authorization. First verify that Git can authenticate as the intended user, then confirm that the account has permission to perform the required repository operation.
