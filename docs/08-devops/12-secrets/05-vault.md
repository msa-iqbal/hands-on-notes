# HashiCorp Vault

HashiCorp Vault is a secrets-management platform designed to securely store, access, distribute, and manage sensitive information.

It provides centralized control over secrets such as database credentials, API keys, cloud credentials, encryption keys, certificates, and access tokens.

Vault is commonly used in DevOps environments to protect application credentials, automate secret delivery, generate temporary credentials, and enforce access policies.

# 🗁 What Is HashiCorp Vault?

Vault acts as a centralized security service between applications and sensitive information.

Instead of embedding credentials directly into application code, applications authenticate with Vault and request the secrets they are authorized to access.

```text
Application
     |
     | Authenticate
     v
HashiCorp Vault
     |
     | Check Identity and Policy
     v
Secret Engine
     |
     | Return Authorized Secret
     v
Application
```

Vault controls access to secrets through authentication methods, policies, and secret engines.

# 🗁 Why Use HashiCorp Vault?

Traditional secret-management approaches often rely on configuration files, environment variables, or manually distributed credentials.

These approaches become difficult to manage as infrastructure grows.

Vault provides:

* Centralized secret storage.
* Authentication and authorization.
* Fine-grained access policies.
* Dynamic credential generation.
* Secret versioning.
* Credential rotation and revocation.
* Encryption services.
* Certificate management.
* Audit logging.
* Integration with cloud platforms and orchestration systems.

# 🗁 Core Concepts of Vault

Understanding Vault requires familiarity with its major components.

| Component | Responsibility |
|---|---|
| Vault Server | Handles requests and manages secrets |
| Storage Backend | Persists Vault data |
| Authentication Method | Verifies client identity |
| Policy | Defines permitted operations |
| Secret Engine | Provides secret-management functionality |
| Token | Represents an authenticated Vault client |
| Lease | Defines the lifetime of leased credentials |
| Audit Device | Records Vault API activity |
| Seal Mechanism | Protects access to Vault's encryption key material |

These components work together to provide controlled secret access.

# 🗁 Vault Architecture

Vault uses a client-server architecture.

```text
+-----------------------------+
|       Applications          |
|                             |
|   Web App / API / CI/CD     |
+--------------+--------------+
               |
               | HTTPS API
               v
+-----------------------------+
|       Vault Server          |
|                             |
|  Authentication             |
|  Authorization              |
|  Secret Engines             |
|  Lease Management           |
|  Audit Devices              |
+--------------+--------------+
               |
               v
+-----------------------------+
|      Storage Backend        |
|                             |
|   Encrypted Vault Data      |
+-----------------------------+
```

Applications communicate with Vault through its API or client tools.

The Vault server authenticates requests, evaluates policies, and interacts with the appropriate secret engine.

# 🗁 Installing HashiCorp Vault

Vault can be installed on Linux, macOS, and Windows.

It can also run inside containers and Kubernetes environments.

On Debian-based Linux systems, installation can be performed through HashiCorp's official package repository.

Example:

```bash
sudo apt-get update
sudo apt-get install -y wget gpg coreutils

wget -O- https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor \
  -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(. /etc/os-release && echo "$VERSION_CODENAME") main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt-get update
sudo apt-get install vault
```

Verify installation:

```bash
vault version
```

The output displays the installed Vault version.

For production deployments, use an approved version and follow the installation and upgrade documentation for the target platform.

# 🗁 Running Vault in Development Mode

Vault provides a development server for experimentation and learning.

Start the development server:

```bash
vault server -dev
```

Development mode provides a temporary, in-memory Vault instance with simplified initialization and unsealing.

The server displays a root token and address.

Configure the CLI:

```bash
export VAULT_ADDR='http://127.0.0.1:8200'
```

Authenticate using the development token displayed by the server:

```bash
vault login
```

Enter the displayed token when prompted.

Check server status:

```bash
vault status
```

Development mode is intended for testing, not production deployment. It does not provide the durability and security configuration expected of a production Vault cluster.

# 🗁 Vault Server Configuration

Vault uses configuration files written in HCL or JSON.

Example configuration:

```hcl
ui = true

api_addr = "https://vault.example.com:8200"

storage "file" {
  path = "/opt/vault/data"
}

listener "tcp" {
  address       = "0.0.0.0:8200"
  tls_cert_file = "/etc/vault.d/tls/vault.crt"
  tls_key_file  = "/etc/vault.d/tls/vault.key"
}

disable_mlock = true
```

Save the configuration as:

```text
/etc/vault.d/vault.hcl
```

Important configuration sections:

* `ui`: Enables the web interface.
* `api_addr`: Advertises the API address.
* `storage`: Configures persistent storage.
* `listener`: Defines the network interface and TLS configuration.
* `disable_mlock`: Controls memory-locking behavior.

The example uses file storage for illustration. Production deployments should select a supported storage architecture appropriate to their availability, durability, and operational requirements.

# 🗁 Starting Vault as a Service

Vault can run as a systemd service on Linux.

Example service configuration:

```ini
[Unit]
Description=HashiCorp Vault
After=network-online.target
Wants=network-online.target

[Service]
User=vault
Group=vault
ExecStart=/usr/bin/vault server -config=/etc/vault.d/vault.hcl
ExecReload=/bin/kill --signal HUP $MAINPID
Restart=on-failure
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

Save it as:

```text
/etc/systemd/system/vault.service
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable the service:

```bash
sudo systemctl enable vault
```

Start Vault:

```bash
sudo systemctl start vault
```

Check service status:

```bash
sudo systemctl status vault
```

The service must be initialized and unsealed before normal Vault operations are available.

# 🗁 Vault Initialization

A newly configured Vault server must be initialized before it can manage secrets.

Initialize Vault:

```bash
vault operator init
```

Initialization generates:

* Unseal key shares.
* An initial root token.
* Encryption-related initialization material.

The number of key shares and the threshold required for unsealing can be configured.

For example, an initialization configuration might use five shares with three required to unseal.

Initialization should be performed only once for a new Vault storage cluster.

Protect initialization output carefully. Unseal keys and root tokens provide powerful access and must not be stored in ordinary application configuration files or public repositories.

# 🗁 Vault Sealing and Unsealing

Vault uses a seal mechanism to protect its encryption key material.

When Vault is sealed, it cannot perform normal secret-management operations.

The unseal process makes the required key material available so Vault can access its storage.

Check status:

```bash
vault status
```

Manually unseal Vault using the required key shares:

```bash
vault operator unseal
```

Repeat with distinct valid shares until the configured threshold is reached.

Example conceptual configuration:

```text
Total Unseal Shares: 5
Required Threshold: 3

Share 1 + Share 2 + Share 3
             |
             v
       Vault Unsealed
```

In production, unseal material should be distributed securely among authorized custodians.

Auto-unseal can use supported external key-management systems, such as cloud KMS or HSM-backed mechanisms, depending on the deployment architecture.

# 🗁 Vault Authentication Methods

Authentication methods determine how users, applications, and services prove their identity to Vault.

Common authentication methods include:

| Method | Typical Use |
|---|---|
| Token | Direct Vault authentication |
| Userpass | Username and password authentication |
| AppRole | Machine and application authentication |
| Kubernetes | Workloads running in Kubernetes |
| AWS IAM | AWS workloads and identities |
| JWT/OIDC | Federated identity and single sign-on |
| LDAP | Enterprise directory authentication |
| TLS Certificates | Certificate-based authentication |

Authentication establishes identity. Policies determine what that identity is permitted to do.

# 🗁 Token Authentication

Vault uses tokens to authorize API operations.

After successful authentication, a client receives a token.

Example:

```bash
vault login
```

Enter a valid token when prompted.

Display the current token's information:

```bash
vault token lookup
```

Tokens can have properties such as:

* Time to live.
* Policies.
* Renewal permissions.
* Explicit maximum lifetime.
* Token type.
* Access restrictions.

A token should be treated as a sensitive credential.

Avoid placing privileged tokens directly into source code, shell history, or publicly accessible configuration files.

# 🗁 AppRole Authentication

AppRole is an authentication method commonly used for machine-to-machine authentication.

It uses two important values:

* Role ID
* Secret ID

Enable AppRole:

```bash
vault auth enable approle
```

Create a policy:

```hcl
path "secret/data/application/*" {
  capabilities = ["read"]
}
```

Save it as:

```text
application-policy.hcl
```

Load the policy:

```bash
vault policy write application-policy application-policy.hcl
```

Create an AppRole:

```bash
vault write auth/approle/role/application \
  token_policies="application-policy" \
  token_ttl=1h \
  token_max_ttl=4h
```

Retrieve its Role ID:

```bash
vault read auth/approle/role/application/role-id
```

Generate a Secret ID:

```bash
vault write -f auth/approle/role/application/secret-id
```

Authenticate:

```bash
vault write auth/approle/login \
  role_id="ROLE_ID" \
  secret_id="SECRET_ID"
```

Vault returns a client token when authentication succeeds.

The Secret ID must be delivered securely. Hardcoding it into an application image defeats the purpose of centralized secret management.

# 🗁 Vault Policies

Policies define which API paths an authenticated identity can access and what operations it can perform.

Vault policies use HCL syntax.

Example:

```hcl
path "secret/data/application/*" {
  capabilities = ["read"]
}
```

This policy permits reading matching KV version 2 secret data paths.

Common capabilities include:

| Capability | Meaning |
|---|---|
| create | Create a resource |
| read | Read a resource |
| update | Modify a resource |
| delete | Delete a resource |
| list | List resources |
| sudo | Access privileged operations |
| deny | Explicitly deny access |

Create a policy:

```bash
vault policy write application-policy application-policy.hcl
```

List policies:

```bash
vault policy list
```

Read a policy:

```bash
vault policy read application-policy
```

Use narrowly scoped policies rather than granting broad access to all secret paths.

# 🗁 Secret Engines

Secret engines are Vault components responsible for storing, generating, or managing secrets.

Common secret engines include:

| Secret Engine | Purpose |
|---|---|
| KV | Store static key-value secrets |
| Database | Generate database credentials |
| AWS | Generate AWS credentials |
| PKI | Issue and manage certificates |
| Transit | Provide encryption and cryptographic operations |
| SSH | Manage SSH certificate-based access |
| LDAP | Manage LDAP credentials |
| Cloud | Generate supported cloud credentials |

Enable a secret engine at a chosen path.

For example:

```bash
vault secrets enable -path=secret kv-v2
```

List enabled engines:

```bash
vault secrets list
```

The mount path determines where the engine is accessed through Vault.

# 🗁 KV Secret Engine

The Key-Value secret engine stores static key-value secrets.

Vault supports KV version 1 and KV version 2.

KV version 2 provides versioning and additional lifecycle capabilities.

Enable KV version 2:

```bash
vault secrets enable -path=secret kv-v2
```

Write a secret:

```bash
vault kv put secret/application \
  username="app_user" \
  password="example-password"
```

Read a secret:

```bash
vault kv get secret/application
```

Read a specific field:

```bash
vault kv get -field=username secret/application
```

Delete the latest version:

```bash
vault kv delete secret/application
```

The KV version 2 engine maintains secret versions and supports additional deletion and destruction operations.

Avoid placing real production passwords directly in command-line examples or shell history.

# 🗁 Secret Versioning in KV v2

KV version 2 stores multiple versions of a secret.

Update a secret:

```bash
vault kv put secret/application \
  username="app_user" \
  password="new-password"
```

Read metadata:

```bash
vault kv metadata get secret/application
```

Read a specific version:

```bash
vault kv get -version=1 secret/application
```

Soft-delete a version:

```bash
vault kv delete -versions=1 secret/application
```

Undelete a version:

```bash
vault kv undelete -versions=1 secret/application
```

Permanently destroy a version:

```bash
vault kv destroy -versions=1 secret/application
```

Versioning helps with controlled secret updates, but it does not replace a credential-revocation procedure.

# 🗁 Database Secret Engine

The database secret engine can generate temporary database credentials.

Enable the engine:

```bash
vault secrets enable database
```

Configure a PostgreSQL connection:

```bash
vault write database/config/postgresql \
  plugin_name="postgresql-database-plugin" \
  allowed_roles="application-role" \
  connection_url="postgresql://{{username}}:{{password}}@postgres.internal:5432/application_db?sslmode=require" \
  username="vault_admin" \
  password="vault-admin-password"
```

Create a database role:

```bash
vault write database/roles/application-role \
  db_name="postgresql" \
  creation_statements="CREATE ROLE '{{name}}' WITH LOGIN PASSWORD '{{password}}'; GRANT CONNECT ON DATABASE application_db TO '{{name}}';" \
  default_ttl="1h" \
  max_ttl="24h"
```

Request temporary credentials:

```bash
vault read database/creds/application-role
```

Vault generates a username and password according to the configured role.

The generated credentials are associated with a lease and can be revoked when appropriate.

Production database configurations should use TLS, tightly restricted database privileges, and a dedicated Vault database account.

# 🗁 Dynamic Secrets

Dynamic secrets are generated when requested rather than being permanently stored as static credentials.

For example:

```text
Application
    |
    v
Vault
    |
    v
Database Secret Engine
    |
    v
Temporary Database Account
    |
    v
Application
```

Dynamic credentials typically have:

* A generated username.
* A generated password or credential.
* A lease duration.
* A renewal policy where supported.
* A revocation mechanism.

This reduces the risk associated with shared, long-lived database passwords.

# 🗁 Leases and TTL

A lease defines the lifetime of a leased secret or token.

TTL means Time To Live.

For example:

```text
Credential Issued
       |
       v
TTL = 1 Hour
       |
       v
Credential Active
       |
       v
Lease Expires
       |
       v
Credential Revoked
```

Inspect a lease:

```bash
vault lease lookup <LEASE_ID>
```

Renew a renewable lease:

```bash
vault lease renew <LEASE_ID>
```

Revoke a lease:

```bash
vault lease revoke <LEASE_ID>
```

Not all secrets have leases. Static KV secrets, for example, are not automatically revoked simply because time has passed.

# 🗁 Vault PKI Secret Engine

The PKI secret engine provides certificate authority functionality.

It can issue certificates for internal services and infrastructure components.

Enable PKI:

```bash
vault secrets enable pki
```

Generate a root CA:

```bash
vault write pki/root/generate/internal \
  common_name="internal.example.com" \
  ttl="8760h"
```

Configure allowed domains:

```bash
vault write pki/roles/internal-services \
  allowed_domains="internal.example.com" \
  allow_subdomains=true \
  max_ttl="720h"
```

Issue a certificate:

```bash
vault write pki/issue/internal-services \
  common_name="api.internal.example.com" \
  ttl="24h"
```

Vault returns certificate material according to the configured PKI role.

Short-lived certificates can reduce the exposure associated with long-lived private-key and certificate arrangements.

Production PKI architecture requires careful planning for CA hierarchy, trust distribution, key protection, and certificate revocation.

# 🗁 Vault Transit Secret Engine

The Transit engine provides cryptographic operations through Vault.

It can encrypt and decrypt data without requiring the application to manage encryption keys directly.

Enable Transit:

```bash
vault secrets enable transit
```

Create an encryption key:

```bash
vault write -f transit/keys/application-key
```

Encrypt data:

```bash
vault write transit/encrypt/application-key \
  plaintext="$(printf 'sensitive-data' | base64)"
```

Decrypt data:

```bash
vault write transit/decrypt/application-key \
  ciphertext="vault:v1:EXAMPLE_CIPHERTEXT"
```

The example ciphertext is illustrative; use the actual ciphertext returned by the encryption operation.

Transit is useful when applications need cryptographic services without directly handling long-term encryption keys.

# 🗁 Vault Audit Devices

Audit devices record API requests and responses for security monitoring.

Enable a file audit device:

```bash
vault audit enable file file_path=/var/log/vault/audit.log
```

List audit devices:

```bash
vault audit list
```

Audit records can help identify:

* Authentication attempts.
* Secret retrieval operations.
* Policy-related failures.
* Token usage.
* Administrative operations.

Vault audit logs use structured records and HMAC protection for selected sensitive values.

Audit logs should be forwarded to a protected logging platform and monitored for suspicious activity.

# 🗁 Vault Storage Backends

Vault requires persistent storage for its data.

Common deployment choices include:

* Integrated Storage using Raft.
* Supported cloud storage backends.
* Other supported external storage systems.

Integrated Storage uses Raft consensus to provide replicated storage.

A simplified cluster architecture:

```text
             Vault Client
                  |
                  v
          Vault Load Balancer
                  |
        +---------+---------+
        |         |         |
        v         v         v
      Node 1    Node 2    Node 3
        |         |         |
        +---------+---------+
                  |
           Raft Replication
```

A production cluster should be designed for availability, backup, recovery, and secure network communication.

# 🗁 Vault High Availability

Vault supports high-availability deployments.

A cluster can contain multiple Vault nodes sharing a supported storage architecture.

In integrated Raft deployments:

* One node acts as the active node.
* Other nodes can operate as standby nodes.
* Raft maintains replicated storage state.
* A standby can become active when leadership changes.

High availability requires appropriate cluster sizing, network connectivity, storage performance, and failure-domain planning.

# 🗁 Vault Backup and Recovery

Vault data must be protected through regular backups.

For Integrated Storage, create a Raft snapshot:

```bash
vault operator raft snapshot save vault-backup.snap
```

Inspect a snapshot:

```bash
vault operator raft snapshot inspect vault-backup.snap
```

Restore a snapshot:

```bash
vault operator raft snapshot restore vault-backup.snap
```

Snapshot operations require appropriate privileges and a supported Vault deployment configuration.

Backup files contain sensitive Vault data and must be encrypted, access-controlled, and stored securely.

A backup is useful only when its restoration process has been tested.

# 🗁 Vault Web UI

Vault provides a web-based interface for administration and secret management.

The UI can be enabled through configuration:

```hcl
ui = true
```

For a local development server, the UI is commonly available at:

```text
http://127.0.0.1:8200/ui
```

The interface can be used to:

* Authenticate.
* Browse secret engines.
* Read and write KV secrets.
* Manage policies.
* Inspect authentication methods.
* Review selected operational information.

Production access should use HTTPS and appropriate identity controls.

# 🗁 Vault CLI Reference

Common Vault commands:

| Command | Purpose |
|---|---|
| `vault status` | Display server status |
| `vault login` | Authenticate |
| `vault token lookup` | Inspect current token |
| `vault secrets list` | List secret engines |
| `vault secrets enable` | Enable a secret engine |
| `vault auth list` | List authentication methods |
| `vault auth enable` | Enable authentication |
| `vault policy list` | List policies |
| `vault policy read` | Read a policy |
| `vault kv put` | Write a KV secret |
| `vault kv get` | Read a KV secret |
| `vault kv delete` | Delete a KV secret |
| `vault lease lookup` | Inspect a lease |
| `vault lease renew` | Renew a lease |
| `vault lease revoke` | Revoke a lease |
| `vault audit list` | List audit devices |

# 🗁 Integrating Vault with Applications

Applications can communicate with Vault through its HTTP API or supported client libraries.

Example HTTP request:

```bash
curl \
  --header "X-Vault-Token: $VAULT_TOKEN" \
  --request GET \
  "$VAULT_ADDR/v1/secret/data/application"
```

The response contains a structured JSON object with secret data and metadata.

For KV version 2, secret values are nested under the response's `data.data` field.

Node.js applications can use an HTTP client:

```javascript
const response = await fetch(
  `${process.env.VAULT_ADDR}/v1/secret/data/application`,
  {
    headers: {
      "X-Vault-Token": process.env.VAULT_TOKEN,
    },
  }
);

if (!response.ok) {
  throw new Error(`Vault request failed: ${response.status}`);
}

const result = await response.json();

const databasePassword = result.data.data.password;
```

The example demonstrates the API interaction. Production applications should use a secure authentication flow, protect tokens, validate responses, and handle token renewal and expiration.

# 🗁 Vault Integration with Kubernetes

Vault can authenticate Kubernetes workloads using Kubernetes service account identities.

A typical integration:

```text
Kubernetes Pod
      |
      | Service Account Token
      v
Vault Kubernetes Authentication
      |
      | Validate Workload Identity
      v
Vault Policy
      |
      v
Authorized Secret Access
      |
      v
Application Container
```

Enable Kubernetes authentication:

```bash
vault auth enable kubernetes
```

Configure the authentication method with the appropriate Kubernetes API address and token-review configuration.

Create a role that binds a Vault policy to a Kubernetes service account and namespace:

```bash
vault write auth/kubernetes/role/application \
  bound_service_account_names="application-sa" \
  bound_service_account_namespaces="production" \
  policies="application-policy" \
  ttl="1h"
```

Applications can authenticate using their Kubernetes service account token.

The exact configuration depends on cluster networking, Kubernetes version, service account token handling, and Vault deployment architecture.

# 🗁 Vault Integration with CI/CD

Vault can provide deployment credentials to CI/CD workflows.

A secure architecture can use workload identity federation:

```text
CI/CD Workflow
      |
      v
Trusted Identity Provider
      |
      v
Vault Authentication
      |
      v
Vault Policy Evaluation
      |
      v
Temporary Deployment Credential
      |
      v
Deployment Target
```

This avoids placing permanent Vault root tokens or cloud administrator credentials inside CI/CD configuration.

The authentication method and policy should restrict access to the intended repository, workflow, environment, or workload identity.

# 🗁 Vault Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| Vault is sealed | Server restarted or seal operation occurred | Run `vault status` |
| Authentication failed | Invalid token or incorrect authentication configuration | Check authentication method |
| Permission denied | Policy does not allow requested operation | Review policy paths and capabilities |
| Secret not found | Incorrect mount path or secret name | Run `vault secrets list` |
| Lease expired | Credential reached its TTL | Inspect lease and request a new credential |
| Vault unavailable | Service, network, or storage problem | Check service and server logs |
| TLS connection error | Certificate or trust configuration issue | Verify TLS certificates and CA trust |
| Raft cluster unhealthy | Node or replication problem | Inspect cluster status and logs |
| API request rejected | Incorrect endpoint or payload | Verify API path and request format |
| Secret rotation failed | Target service or rotation workflow error | Inspect rotation logs and secret version |

Useful commands:

```bash
vault status
```

```bash
vault operator raft list-peers
```

```bash
sudo journalctl -u vault -f
```

# 🗁 Vault Security Best Practices

* Use TLS for all production Vault communication.
* Avoid development mode in production.
* Use least-privilege policies.
* Prefer workload identity and short-lived credentials.
* Protect root tokens and unseal material.
* Enable audit logging.
* Use a supported and resilient storage architecture.
* Configure backups and test restoration.
* Restrict administrative access.
* Use dedicated authentication methods for applications.
* Rotate credentials and revoke unnecessary access.
* Monitor authentication failures and unusual secret access.
* Protect audit logs and backup snapshots.
* Keep Vault and its dependencies updated.
* Separate administrative and application identities.
* Review policies and authentication roles periodically.

# 🗁 Practical Vault Workflow

A basic application secret-management workflow:

```mermaid
flowchart TD
    A["Deploy Vault"] --> B["Initialize and Unseal"]
    B --> C["Enable Secret Engine"]
    C --> D["Create Secret"]
    D --> E["Create Access Policy"]
    E --> F["Configure Authentication"]
    F --> G["Authenticate Application"]
    G --> H["Retrieve Authorized Secret"]
    H --> I["Application Uses Secret"]
    I --> J["Audit and Monitor"]
    J --> K["Rotate or Revoke Secret"]
```

# 🗁 Key Takeaways

* HashiCorp Vault centralizes secret storage and access management.
* Authentication methods establish client identity.
* Policies determine which operations an identity can perform.
* Secret engines store, generate, or manage different types of secrets.
* KV version 2 provides versioned static secret storage.
* Dynamic secret engines generate temporary credentials.
* Leases control the lifetime of supported credentials.
* PKI manages certificate issuance, while Transit provides cryptographic services.
* Audit devices record Vault activity.
* Integrated Storage with Raft supports replicated Vault deployments.
* Kubernetes and CI/CD systems can authenticate workloads to Vault.
* Production Vault deployments require secure initialization, TLS, backups, access controls, monitoring, and recovery planning.
