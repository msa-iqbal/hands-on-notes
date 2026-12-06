# Ansible Vault

Ansible Vault is a built-in feature of Ansible that encrypts sensitive data used in automation projects.

Infrastructure automation frequently requires confidential information, including:

* Database passwords.
* API tokens.
* SSH private keys.
* Application credentials.
* Cloud provider secrets.
* TLS private keys.
* Service account passwords.

Storing these values in plaintext configuration files creates security risks. Anyone with access to those files could potentially obtain the credentials.

Ansible Vault protects sensitive information by encrypting files or individual variables so that only authorized users with the correct Vault password can decrypt and access them.

# 🗁 Understanding Ansible Vault

Ansible Vault uses encryption to protect sensitive content at rest.

Without encryption, a variable file might contain:

```yaml
---
database_host: db.example.com
database_user: application
database_password: SuperSecretPassword
```

Anyone who can read this file can access the database password.

With Ansible Vault, the file is encrypted and its contents are not directly readable.

Ansible decrypts the required data during playbook execution when the correct Vault password is provided.

# 🗁 How Ansible Vault Works

The general workflow is:

1. Create a file containing sensitive information.
2. Encrypt the file using Ansible Vault.
3. Store the encrypted file in the project.
4. Provide the Vault password when executing a playbook.
5. Ansible decrypts the data when it is needed.
6. Tasks use the decrypted variables during execution.

```text
Sensitive Variables
        |
        v
Ansible Vault Encryption
        |
        v
Encrypted YAML File
        |
        v
Version Control
        |
        v
Vault Password Provided
        |
        v
Ansible Decryption
        |
        v
Playbook Execution
```

The encrypted file can be stored in version control without exposing its plaintext contents, provided the Vault password and other decryption credentials are protected separately.

# 🗁 Creating an Encrypted File

Use `ansible-vault create` to create a new encrypted file.

```bash
ansible-vault create secrets.yml
```

Ansible opens the configured editor and prompts for a Vault password.

Enter sensitive variables:

```yaml
---
database_host: db.example.com
database_user: application
database_password: SuperSecretPassword

api_token: example-secret-token
```

Save and close the editor.

Ansible encrypts the file automatically.

The encrypted file begins with a header similar to:

```text
$ANSIBLE_VAULT;1.1;AES256
```

The remaining content is encrypted data rather than readable YAML.

# 🗁 Encrypting an Existing File

Use `ansible-vault encrypt` to encrypt an existing plaintext file.

Create a variable file:

`group_vars/production/secrets.yml`

```yaml
---
database_password: SuperSecretPassword
api_token: example-secret-token
```

Encrypt it:

```bash
ansible-vault encrypt group_vars/production/secrets.yml
```

Ansible prompts for a Vault password and encrypts the file in place.

You can encrypt multiple files in one command:

```bash
ansible-vault encrypt database.yml api.yml credentials.yml
```

# 🗁 Viewing an Encrypted File

Use `ansible-vault view` to display the decrypted contents without permanently changing the encrypted file.

```bash
ansible-vault view secrets.yml
```

Ansible prompts for the Vault password.

After successful authentication, the plaintext content is displayed in the terminal.

This command is useful when inspecting encrypted configuration during troubleshooting.

# 🗁 Editing an Encrypted File

Use `ansible-vault edit` to modify an encrypted file.

```bash
ansible-vault edit secrets.yml
```

The workflow is:

1. Ansible requests the Vault password.
2. The encrypted file is temporarily decrypted for editing.
3. The configured editor opens the plaintext content.
4. Changes are saved.
5. Ansible encrypts the updated content again.

The encrypted file remains encrypted after editing.

# 🗁 Decrypting an Encrypted File

Use `ansible-vault decrypt` to permanently decrypt a file.

```bash
ansible-vault decrypt secrets.yml
```

After successful decryption, the file contains readable plaintext.

Use this command only when plaintext storage is genuinely required.

For normal playbook execution, it is better to leave sensitive files encrypted.

# 🗁 Encrypting Individual Variables

Ansible Vault can encrypt individual strings instead of encrypting an entire YAML file.

Use `ansible-vault encrypt_string`:

```bash
ansible-vault encrypt_string 'SuperSecretPassword'
```

Ansible prompts for a Vault password and produces an encrypted variable.

Example output structure:

```yaml
!vault |
          $ANSIBLE_VAULT;1.1;AES256
          663864623765...
```

You can also provide a variable name:

```bash
ansible-vault encrypt_string \
  --name 'database_password' \
  'SuperSecretPassword'
```

The output can be copied into a YAML file:

```yaml
---
database_host: db.example.com

database_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          663864623765...
```

The encrypted variable can be used like an ordinary variable after Ansible decrypts it.

# 🗁 Encrypting a Variable from Standard Input

Avoid placing sensitive values directly in shell command arguments because command arguments can be exposed through shell history or process inspection.

An alternative is to read the value from standard input:

```bash
read -s -p "Enter database password: " SECRET
echo

printf '%s' "$SECRET" | ansible-vault encrypt_string \
  --stdin-name database_password

unset SECRET
```

The `-s` option prevents the password from being displayed while typing.

This technique reduces exposure through command history, although shell variables and terminal handling still require appropriate protection.

# 🗁 Running Playbooks with Encrypted Files

Ansible can automatically decrypt Vault-encrypted files when it loads them as variables.

Example project:

```text
ansible-project/
├── inventory/
│   └── hosts.ini
├── group_vars/
│   └── production/
│       ├── main.yml
│       └── secrets.yml
├── playbooks/
│   └── deploy.yml
└── ansible.cfg
```

Encrypted variables:

`group_vars/production/secrets.yml`

```yaml
---
database_user: application
database_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          663864623765...
```

Playbook:

`playbooks/deploy.yml`

```yaml
---
- name: Deploy Application
  hosts: production
  become: true

  tasks:
    - name: Display Database Username
      ansible.builtin.debug:
        msg: "Database user: {{ database_user }}"

    - name: Verify Database Password Exists
      ansible.builtin.assert:
        that:
          - database_password is defined
          - database_password | length > 0
        fail_msg: "Database password is missing."
```

Run the playbook:

```bash
ansible-playbook -i inventory/hosts.ini \
  playbooks/deploy.yml \
  --ask-vault-pass
```

Ansible prompts for the Vault password and decrypts the encrypted variable when required.

# 🗁 Using a Vault Password File

Instead of entering the Vault password interactively every time, you can use a password file.

Create a protected password file:

```bash
printf '%s' 'MyVaultPassword' > .vault_pass
chmod 600 .vault_pass
```

Execute a playbook:

```bash
ansible-playbook site.yml \
  --vault-password-file .vault_pass
```

Ansible reads the password from the specified file.

A password file is convenient for local automation, but it must be protected carefully.

Do not commit a plaintext Vault password file to version control.

For automated environments, prefer a protected CI/CD secret, an appropriate secret manager, or a secured password-client script.

# 🗁 Configuring Vault in ansible.cfg

You can configure a Vault password file in the Ansible configuration file.

Example:

`ansible.cfg`

```ini
[defaults]
inventory = ./inventory/hosts.ini
roles_path = ./roles

vault_password_file = ./.vault_pass
```

Now playbooks can use the configured password file without explicitly specifying it every time.

```bash
ansible-playbook site.yml
```

The configured password file must still be protected and excluded from version control.

# 🗁 Using Vault Password Prompts

Use `--ask-vault-pass` when you want Ansible to request the password interactively.

```bash
ansible-playbook site.yml --ask-vault-pass
```

This approach avoids storing the password in a plaintext file.

It is particularly useful for manual operations.

# 🗁 Encrypting Multiple Files

Ansible Vault supports encrypting multiple files together.

```bash
ansible-vault encrypt \
  group_vars/production/database.yml \
  group_vars/production/api.yml \
  group_vars/production/cloud.yml
```

Decrypt multiple files:

```bash
ansible-vault decrypt \
  group_vars/production/database.yml \
  group_vars/production/api.yml \
  group_vars/production/cloud.yml
```

Inspect an encrypted file:

```bash
ansible-vault view group_vars/production/database.yml
```

# 🗁 Using Multiple Vault Passwords

Large infrastructure projects may have different teams or environments that require separate encryption credentials.

Ansible supports Vault IDs to identify different Vault passwords.

For example:

* `development` for development secrets.
* `staging` for staging secrets.
* `production` for production secrets.

Create a file encrypted with a Vault ID:

```bash
ansible-vault encrypt \
  --vault-id production@prompt \
  production-secrets.yml
```

Ansible prompts for the production Vault password.

To use a password file:

```bash
ansible-vault encrypt \
  --vault-id production@.vault_pass_production \
  production-secrets.yml
```

The Vault ID identifies which password should be used.

# 🗁 Running Playbooks with Vault IDs

Provide one or more Vault IDs during execution.

```bash
ansible-playbook site.yml \
  --vault-id development@.vault_pass_development \
  --vault-id production@.vault_pass_production
```

Ansible uses the corresponding Vault passwords to decrypt encrypted content.

For interactive password entry:

```bash
ansible-playbook site.yml \
  --vault-id development@prompt \
  --vault-id production@prompt
```

Vault IDs are particularly useful when a project contains encrypted data from multiple environments or teams.

# 🗁 Re-Keying Encrypted Files

Changing a Vault password is called re-keying.

Use `ansible-vault rekey`:

```bash
ansible-vault rekey secrets.yml
```

Ansible requests the current password and then asks for a new password.

The file is encrypted again using the new password.

For Vault ID-based encryption:

```bash
ansible-vault rekey \
  --vault-id old-production@prompt \
  --new-vault-id new-production@prompt \
  secrets.yml
```

Re-keying is useful when:

* A Vault password must be rotated.
* A team member leaves the organization.
* A password is suspected of being compromised.
* An organization changes its secret-management policy.

Re-keying an encrypted file does not automatically update copies of that file or other secrets stored elsewhere.

# 🗁 Vault Encryption Formats

Ansible Vault supports different encrypted file formats.

A common header is:

```text
$ANSIBLE_VAULT;1.1;AES256
```

A Vault ID-aware format can look like:

```text
$ANSIBLE_VAULT;1.2;AES256;production
```

The header contains metadata about the encryption format and may identify the Vault ID.

The encrypted payload is not intended to be edited manually.

Use Ansible Vault commands to create, inspect, update, and re-encrypt Vault data.

# 🗁 Using Vault with Group Variables

A common approach is to separate ordinary configuration from sensitive variables.

Example:

```text
group_vars/
└── production/
    ├── main.yml
    └── vault.yml
```

Ordinary configuration:

`group_vars/production/main.yml`

```yaml
---
database_host: db.example.com
database_port: 5432
database_name: application_db
database_user: application
```

Sensitive configuration:

`group_vars/production/vault.yml`

```yaml
---
vault_database_password: SuperSecretPassword
vault_api_token: example-secret-token
```

Encrypt the sensitive file:

```bash
ansible-vault encrypt group_vars/production/vault.yml
```

Reference its values through ordinary variable names:

`group_vars/production/main.yml`

```yaml
---
database_host: db.example.com
database_port: 5432
database_name: application_db
database_user: application

database_password: "{{ vault_database_password }}"
api_token: "{{ vault_api_token }}"
```

This approach separates sensitive data from normal configuration.

The `vault_` prefix also makes the origin of encrypted variables clear.

# 🗁 Using Vault with Roles

Roles can consume encrypted variables without requiring special encryption logic inside their tasks.

Example project:

```text
ansible-project/
├── group_vars/
│   └── production/
│       └── vault.yml
├── roles/
│   └── database/
│       ├── defaults/
│       │   └── main.yml
│       └── tasks/
│           └── main.yml
└── site.yml
```

Encrypted variables:

`group_vars/production/vault.yml`

```yaml
---
vault_database_password: SuperSecretPassword
```

Role defaults:

`roles/database/defaults/main.yml`

```yaml
---
database_user: application
database_name: application_db
```

Role tasks:

`roles/database/tasks/main.yml`

```yaml
---
- name: Configure Database Credentials
  ansible.builtin.debug:
    msg: "Database credentials are available for configuration."
  no_log: true
```

The role can reference `vault_database_password` wherever the application requires it.

The `no_log: true` option prevents sensitive task arguments and results from appearing in normal Ansible output.

Use it selectively on tasks that handle secrets.

# 🗁 Protecting Sensitive Task Output

Encrypting variables protects their stored representation, but it does not automatically prevent sensitive values from appearing in task output.

For example, avoid exposing passwords through debug tasks:

```yaml
- name: Display Database Password
  ansible.builtin.debug:
    var: database_password
```

Instead, use:

```yaml
- name: Configure Database Credentials
  ansible.builtin.command:
    argv:
      - /usr/local/bin/configure-database
      - --password
      - "{{ database_password }}"
  no_log: true
```

The exact handling of credentials depends on the command or application. Some programs expose arguments through process listings, so a protected file, standard input, or a dedicated secret interface may be preferable.

`no_log: true` protects Ansible's task output; it does not eliminate every possible exposure outside Ansible.

# 🗁 Vault and Version Control

Encrypted Vault files can be committed to Git because their contents are encrypted.

Example:

```text
ansible-project/
├── group_vars/
│   └── production/
│       ├── main.yml
│       └── vault.yml
├── .gitignore
└── site.yml
```

Example `.gitignore`:

```gitignore
.vault_pass
.vault_pass_*
*.vault-password
```

The encrypted `vault.yml` file remains tracked, while plaintext password files are excluded.

Important practices:

* Never commit Vault passwords.
* Do not commit unencrypted copies of sensitive files.
* Protect access to repositories containing encrypted secrets.
* Restrict access to Vault password files.
* Rotate credentials when exposure is suspected.
* Avoid displaying decrypted values in CI/CD logs.
* Review Git history if plaintext secrets were accidentally committed.

Encrypting a file does not remove sensitive content from earlier Git commits.

If plaintext secrets were committed, rotate the affected credentials and address the repository history separately.

# 🗁 Vault in CI/CD Pipelines

Ansible Vault can be used in automated deployment pipelines.

A CI/CD system can securely provide the Vault password through its secret-management mechanism.

Example shell execution:

```bash
ansible-playbook site.yml \
  --vault-password-file "$ANSIBLE_VAULT_PASSWORD_FILE"
```

Here, `ANSIBLE_VAULT_PASSWORD_FILE` represents a path supplied by the CI/CD environment to a protected password file.

A typical pipeline performs these operations:

1. Checks out the automation repository.
2. Retrieves the Vault password from a protected secret.
3. Executes Ansible playbooks.
4. Decrypts required variables during execution.
5. Applies the requested infrastructure configuration.
6. Removes temporary credential files when appropriate.

Avoid printing the Vault password or decrypted variables in pipeline logs.

Use the CI/CD platform's protected secret mechanism and restrict which workflows, branches, and environments can access production credentials.

# 🗁 Ansible Vault Command Reference

| Command | Purpose |
|---|---|
| `ansible-vault create` | Create an encrypted file |
| `ansible-vault encrypt` | Encrypt existing files |
| `ansible-vault decrypt` | Decrypt files |
| `ansible-vault edit` | Edit encrypted files |
| `ansible-vault view` | Display decrypted contents |
| `ansible-vault encrypt_string` | Encrypt individual values |
| `ansible-vault rekey` | Change encryption password |
| `ansible-vault --help` | Display command help |

Additional options:

```bash
ansible-vault encrypt --help
```

```bash
ansible-vault decrypt --help
```

```bash
ansible-vault encrypt_string --help
```

# 🗁 Best Practices for Ansible Vault

* Encrypt all sensitive configuration before committing it to version control.
* Use separate Vault passwords for different environments when appropriate.
* Store Vault passwords outside the repository.
* Prefer interactive prompts for manual operations.
* Use protected secret stores for automated execution.
* Rotate Vault passwords and underlying application credentials.
* Use `no_log: true` for tasks that process sensitive values.
* Avoid printing secrets through debug tasks.
* Keep encrypted variables separate from ordinary configuration.
* Restrict repository and Vault password access.
* Use Vault IDs to manage multiple encryption identities.
* Never assume encryption protects plaintext copies or task output.
* Test encrypted playbooks in a controlled environment before deployment.

# 🗁 Summary

Ansible Vault provides encryption for sensitive information used in infrastructure automation.

Important capabilities include:

* Creating encrypted files.
* Encrypting existing configuration.
* Encrypting individual variables.
* Viewing and editing encrypted content.
* Decrypting and re-keying files.
* Using password files and interactive prompts.
* Managing multiple Vault passwords with Vault IDs.
* Integrating encrypted variables with inventories and roles.
* Protecting sensitive task output.
* Using Vault in CI/CD pipelines.

Ansible Vault helps teams safely manage credentials and confidential configuration while maintaining automated, repeatable infrastructure workflows.
