# Kubernetes Secrets

A Secret is a Kubernetes API object designed to store and manage sensitive information such as passwords, authentication tokens, API keys, and TLS certificates.

Secrets allow applications to consume confidential configuration without embedding credentials directly into container images or application manifests.

Kubernetes provides mechanisms for exposing Secret data to containers through environment variables, mounted volumes, and other supported integrations.

Secrets are an essential part of Kubernetes application security and credential management.

# 🗁 What Is a Kubernetes Secret?

A Secret stores sensitive data as key-value pairs.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret

type: Opaque

data:
  DB_USERNAME: YWRtaW4=
  DB_PASSWORD: c3VwZXJzZWNyZXQ=
```

The values in `data` are Base64-encoded.

Decoding them produces:

```text
DB_USERNAME=admin
DB_PASSWORD=supersecret
```

Base64 is an encoding mechanism, not encryption. Anyone who can read the Secret data can decode it.

# 🗁 Why Secrets Are Needed

Applications commonly require credentials to communicate with external services.

Examples include:

* Database passwords.
* API tokens.
* Cloud provider credentials.
* Authentication keys.
* TLS certificates.
* SSH private keys.
* Registry authentication credentials.

Secrets provide several benefits:

* Separate confidential data from application code.
* Avoid embedding credentials in container images.
* Centralize credential management.
* Control access through Kubernetes RBAC.
* Provide multiple methods for delivering credentials to containers.
* Support credential rotation and replacement.

# 🗁 Secret Architecture

A Secret is stored in the Kubernetes API and referenced by workloads.

```mermaid
flowchart TD
    A["Administrator or Automation"] --> B["Create Secret"]
    B --> C["Kubernetes API"]
    C --> D["Secret Storage"]
    D --> E["Pod Specification"]
    E --> F["Kubelet"]
    F --> G["Container"]
    G --> H["Environment Variables"]
    G --> I["Mounted Secret Files"]
    H --> J["Application"]
    I --> J
```

The application consumes the credentials through its configured integration.

# 🗁 Secret Types

Kubernetes supports several Secret types.

| Type | Purpose |
|---|---|
| `Opaque` | General-purpose arbitrary sensitive data |
| `kubernetes.io/service-account-token` | Service account token Secret |
| `kubernetes.io/dockercfg` | Legacy Docker registry credentials |
| `kubernetes.io/dockerconfigjson` | Docker registry authentication |
| `kubernetes.io/basic-auth` | Basic authentication credentials |
| `kubernetes.io/ssh-auth` | SSH authentication credentials |
| `kubernetes.io/tls` | TLS certificate and private key |

The `Opaque` type is the default for general-purpose Secrets.

# 🗁 Creating a Secret with YAML

A Secret can be created using a declarative YAML manifest.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret

type: Opaque

data:
  DB_USERNAME: YWRtaW4=
  DB_PASSWORD: c3VwZXJzZWNyZXQ=
```

Save the configuration as `database-secret.yaml`.

Apply it:

```bash
kubectl apply -f database-secret.yaml
```

Verify the Secret:

```bash
kubectl get secrets
```

Inspect its metadata and key names:

```bash
kubectl describe secret database-secret
```

Display the stored representation:

```bash
kubectl get secret database-secret -o yaml
```

The output contains encoded values, not automatically decrypted plaintext.

# 🗁 Creating a Secret with stringData

The `stringData` field allows users to provide plaintext values in a Secret manifest.

Kubernetes converts these values into the Secret's stored `data` representation.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret

type: Opaque

stringData:
  DB_USERNAME: admin
  DB_PASSWORD: supersecret
```

Apply it:

```bash
kubectl apply -f database-secret.yaml
```

Inspect it:

```bash
kubectl get secret database-secret -o yaml
```

The API returns the data in encoded form.

Important characteristics:

* `stringData` is a write-only convenience field.
* It is not returned when retrieving the Secret.
* Values supplied through `stringData` are merged into `data`.
* If the same key exists in both fields, `stringData` takes precedence during creation or update.

Plaintext Secret manifests should not be committed to public repositories.

# 🗁 Creating a Secret with kubectl

Kubernetes can create Secrets directly from command-line arguments.

Example:

```bash
kubectl create secret generic database-secret \
  --from-literal=DB_USERNAME=admin \
  --from-literal=DB_PASSWORD=supersecret
```

Inspect the Secret:

```bash
kubectl get secret database-secret
```

Describe it:

```bash
kubectl describe secret database-secret
```

This approach is convenient for interactive administration and automation.

However, literal credentials may be exposed through shell history or process-related operational records. Prefer controlled secret injection mechanisms in production automation.

# 🗁 Creating a Secret from an Environment File

Create a file named `database.env`:

```env
DB_USERNAME=admin
DB_PASSWORD=supersecret
DB_HOST=database.internal
DB_PORT=5432
```

Create the Secret:

```bash
kubectl create secret generic database-secret \
  --from-env-file=database.env
```

Inspect it:

```bash
kubectl describe secret database-secret
```

This approach is useful when credentials are already managed in environment files.

Protect the source file with appropriate filesystem permissions and exclude it from version control.

# 🗁 Creating a Secret from Files

Secrets can store the contents of files.

For example, create an SSH private key file named `id_rsa` and an associated public key file named `id_rsa.pub`.

Create the Secret:

```bash
kubectl create secret generic ssh-secret \
  --from-file=ssh-privatekey=./id_rsa \
  --from-file=ssh-publickey=./id_rsa.pub
```

The Secret contains two keys:

```text
ssh-privatekey
ssh-publickey
```

This approach can be used for SSH authentication, certificates, and other file-based credentials.

Private key files must be protected from unauthorized access.

# 🗁 Using Secrets as Environment Variables

A Pod can retrieve an individual Secret key through `secretKeyRef`.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: database-client

spec:
  containers:
    - name: application
      image: nginx:alpine

      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: DB_USERNAME

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: DB_PASSWORD
```

The container receives the Secret values as environment variables.

Applications can access them through their normal environment-variable interfaces.

# 🗁 Importing All Secret Values

The `envFrom` field imports all eligible keys from a Secret as environment variables.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: database-client

spec:
  containers:
    - name: application
      image: nginx:alpine

      envFrom:
        - secretRef:
            name: database-secret
```

If the Secret contains:

```yaml
stringData:
  DB_USERNAME: admin
  DB_PASSWORD: supersecret
```

The container receives:

```text
DB_USERNAME=admin
DB_PASSWORD=supersecret
```

A prefix can be added to imported variable names:

```yaml
envFrom:
  - prefix: DATABASE_
    secretRef:
      name: database-secret
```

This helps prevent environment-variable name collisions.

# 🗁 Using Secrets as Volumes

Secrets can be mounted into containers as volumes.

Each Secret key becomes a file inside the mounted directory.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-pod

spec:
  containers:
    - name: application
      image: nginx:alpine

      volumeMounts:
        - name: database-credentials
          mountPath: /etc/database
          readOnly: true

  volumes:
    - name: database-credentials
      secret:
        secretName: database-secret
```

The container receives files such as:

```text
/etc/database/
├── DB_USERNAME
└── DB_PASSWORD
```

The application reads the credential values from these files.

This approach is useful for applications that expect credentials in file-based configuration.

# 🗁 Mounting a Specific Secret Key

A Secret volume can expose only selected keys.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-pod

spec:
  containers:
    - name: application
      image: nginx:alpine

      volumeMounts:
        - name: database-credentials
          mountPath: /etc/database
          readOnly: true

  volumes:
    - name: database-credentials
      secret:
        secretName: database-secret

        items:
          - key: DB_PASSWORD
            path: password
```

Only the selected key is projected into the volume.

The application accesses it through:

```text
/etc/database/password
```

This reduces unnecessary exposure of unrelated Secret entries to a container.

# 🗁 Secret File Permissions

Secret volumes support file permission configuration through `defaultMode`.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-pod

spec:
  containers:
    - name: application
      image: nginx:alpine

      volumeMounts:
        - name: credentials
          mountPath: /etc/credentials
          readOnly: true

  volumes:
    - name: credentials
      secret:
        secretName: database-secret
        defaultMode: 0400
```

The permission value is expressed in octal notation.

Common examples:

| Mode | Meaning |
|---|---|
| `0400` | Owner can read |
| `0440` | Owner and group can read |
| `0444` | Everyone can read |
| `0600` | Owner can read and write |

Actual access also depends on container users, group ownership, and filesystem behavior.

# 🗁 Secrets with Deployments

Secrets are commonly referenced by Deployments.

Example Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: application-secret

type: Opaque

stringData:
  API_TOKEN: example-token
  DB_PASSWORD: example-password
```

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: application

spec:
  replicas: 2

  selector:
    matchLabels:
      app: application

  template:
    metadata:
      labels:
        app: application

    spec:
      containers:
        - name: application
          image: nginx:alpine

          env:
            - name: API_TOKEN
              valueFrom:
                secretKeyRef:
                  name: application-secret
                  key: API_TOKEN

            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: application-secret
                  key: DB_PASSWORD
```

Apply the resources:

```bash
kubectl apply -f application-secret.yaml
kubectl apply -f application-deployment.yaml
```

Verify:

```bash
kubectl get secret
kubectl get deployment
kubectl get pods
```

The Pods receive the credentials through environment variables.

# 🗁 Optional and Required Secret References

Secret references can be optional.

Example:

```yaml
envFrom:
  - secretRef:
      name: optional-secret
      optional: true
```

If the Secret does not exist, the container can start without those optional values.

A required Secret reference can be configured as:

```yaml
envFrom:
  - secretRef:
      name: required-secret
      optional: false
```

If the required Secret or referenced key is unavailable, Kubernetes cannot successfully provide the requested configuration to the container.

By default, Secret references are required unless explicitly marked optional.

# 🗁 Secret Namespaces

Secrets are namespaced Kubernetes resources.

A Pod can reference only Secrets in its own namespace.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret
  namespace: production
```

A Pod in the `production` namespace can reference this Secret.

A Pod in another namespace cannot directly reference it.

Create a Secret in a specific namespace:

```bash
kubectl create secret generic database-secret \
  --from-literal=DB_PASSWORD=supersecret \
  -n production
```

List Secrets across namespaces:

```bash
kubectl get secrets -A
```

Namespaces provide organizational boundaries, but they are not a replacement for appropriate RBAC and other security controls.

# 🗁 Docker Registry Secrets

Kubernetes supports Secrets for authenticating against private container registries.

Create a registry authentication Secret:

```bash
kubectl create secret docker-registry registry-secret \
  --docker-server=registry.example.com \
  --docker-username=registry-user \
  --docker-password=registry-password \
  --docker-email=admin@example.com
```

The resulting Secret uses the type:

```text
kubernetes.io/dockerconfigjson
```

A Pod can reference it through `imagePullSecrets`.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-application

spec:
  imagePullSecrets:
    - name: registry-secret

  containers:
    - name: application
      image: registry.example.com/team/application:1.0
```

The Secret must exist in the same namespace as the Pod.

For production automation, use an approved credential injection process rather than exposing registry passwords in shell history.

# 🗁 TLS Secrets

Kubernetes supports Secrets containing TLS certificates and private keys.

A TLS Secret uses the type:

```text
kubernetes.io/tls
```

Create one from certificate files:

```bash
kubectl create secret tls application-tls \
  --cert=server.crt \
  --key=server.key
```

The Secret contains two standard keys:

```text
tls.crt
tls.key
```

A TLS Secret can be referenced by an Ingress resource.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: application-ingress

spec:
  tls:
    - hosts:
        - example.com
      secretName: application-tls

  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: application-service
                port:
                  number: 80
```

The Ingress controller uses the certificate and private key to provide HTTPS when supported and correctly configured.

# 🗁 Basic Authentication Secrets

Kubernetes supports a Secret type for basic authentication.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: basic-auth-secret

type: kubernetes.io/basic-auth

stringData:
  username: admin
  password: example-password
```

The conventional keys are:

* `username`
* `password`

Applications or controllers can consume these values through environment variables or mounted files.

The Secret type validates the expected key structure, but it does not implement application authentication automatically.

# 🗁 SSH Authentication Secrets

Kubernetes supports SSH authentication Secrets.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ssh-auth-secret

type: kubernetes.io/ssh-auth

data:
  ssh-privatekey: BASE64_ENCODED_PRIVATE_KEY
```

The conventional key is:

```text
ssh-privatekey
```

Create one from an existing private key:

```bash
kubectl create secret generic ssh-auth-secret \
  --type=kubernetes.io/ssh-auth \
  --from-file=ssh-privatekey=./id_rsa
```

The private key should be protected with restrictive filesystem permissions.

# 🗁 Secret Updates and Rotation

Secrets can be updated when credentials change.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret

type: Opaque

stringData:
  DB_USERNAME: admin
  DB_PASSWORD: new-password
```

Apply the updated configuration:

```bash
kubectl apply -f database-secret.yaml
```

The behavior depends on how the Secret is consumed.

| Consumption Method | Update Behavior |
|---|---|
| Environment variables | Existing container environment does not change |
| Normal Secret volume | Updated files are eventually projected |
| `subPath` volume mount | Automatic updates are not propagated |
| Application-level reload | Depends on application implementation |

Environment-variable changes require container recreation to become effective.

Mounted Secret files can receive updates, but applications may need to reload credentials.

A rotation process should coordinate the credential change with the application and the external service.

# 🗁 Restarting Workloads After Secret Updates

Restart a Deployment:

```bash
kubectl rollout restart deployment application
```

Check rollout status:

```bash
kubectl rollout status deployment application
```

Inspect Pods:

```bash
kubectl get pods
```

A versioned Secret naming strategy can provide more explicit deployment behavior:

```text
database-secret-v1
database-secret-v2
database-secret-v3
```

Update the Deployment to reference the new version.

This makes credential changes easier to track and roll back when the external service supports the corresponding credentials.

# 🗁 Immutable Secrets

Kubernetes supports immutable Secrets.

An immutable Secret cannot have its data modified after creation.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret-v1

type: Opaque

immutable: true

stringData:
  DB_USERNAME: admin
  DB_PASSWORD: example-password
```

Benefits include:

* Preventing accidental modifications.
* Reducing unnecessary update watches.
* Supporting versioned credential deployment.
* Making credential changes more explicit.

To use new credentials, create another Secret and update the workload to reference it.

An immutable Secret cannot be made mutable again. It must be deleted and recreated if its data needs to change.

# 🗁 Secret Encryption at Rest

Kubernetes Secret values are not necessarily encrypted in the backing datastore by default.

In clusters using etcd, encryption at rest should be configured when protecting sensitive information.

Kubernetes supports API data encryption through an `EncryptionConfiguration`.

A simplified configuration example:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration

resources:
  - resources:
      - secrets

    providers:
      - aescbc:
          keys:
            - name: key1
              secret: BASE64_ENCODED_ENCRYPTION_KEY

      - identity: {}
```

This example demonstrates the structure of an encryption configuration. A production encryption key must be securely generated, protected, and rotated.

The encryption configuration must be enabled on the API server.

Important considerations:

* Protect encryption keys separately from the encrypted datastore.
* Use a secure key-management strategy.
* Plan encryption-key rotation.
* Re-encrypt existing Secret data when changing encryption configuration.
* Verify that encryption is active rather than assuming configuration alone is sufficient.

Kubernetes also supports integration with external key-management providers through supported encryption mechanisms.

# 🗁 RBAC and Secret Access

Role-Based Access Control (RBAC) determines which users and service accounts can access Secrets.

Reading Secrets requires appropriate permissions.

Example Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
  namespace: production

rules:
  - apiGroups: [""]
    resources:
      - secrets

    verbs:
      - get
      - list
```

Bind the Role to a ServiceAccount:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: secret-reader-binding
  namespace: production

subjects:
  - kind: ServiceAccount
    name: application-sa
    namespace: production

roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: secret-reader
```

The ServiceAccount receives permission to retrieve and list Secrets in the specified namespace.

Avoid granting broad Secret access unless the workload genuinely requires it.

# 🗁 External Secret Management

For larger environments, storing every credential directly in Kubernetes may not provide sufficient operational flexibility.

External secret-management systems can provide centralized credential storage, rotation, auditing, and access policies.

Common solutions include:

* HashiCorp Vault.
* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.
* External Secrets Operator.
* Secrets Store CSI Driver.

An external integration can retrieve credentials from an external system and expose them to Kubernetes workloads through supported mechanisms.

Example architecture:

```mermaid
flowchart TD
    A["External Secret Manager"] --> B["Secret Integration"]
    B --> C["Kubernetes Secret or CSI Volume"]
    C --> D["Application Pod"]
    D --> E["Application Uses Credential"]
```

The exact architecture depends on the integration and whether it synchronizes Kubernetes Secrets or mounts external values directly.

# 🗁 Secret Troubleshooting

**1. Verify that the Secret exists**

```bash
kubectl get secrets
```

**2. Inspect Secret metadata and key names**

```bash
kubectl describe secret database-secret
```

**3. Check the namespace**

```bash
kubectl get secret database-secret -n production
```

Ensure that the Secret and Pod are in the same namespace.

**4. Verify the expected keys**

```bash
kubectl get secret database-secret \
  -o jsonpath='{.data}'
```

This displays encoded values. Avoid exposing the output in shared terminals, logs, or support messages.

**5. Inspect the Pod**

```bash
kubectl describe pod application-pod
```

Review events for missing Secrets or keys.

**6. Inspect mounted files**

```bash
kubectl exec application-pod -- \
  ls -la /etc/database
```

**7. Verify environment-variable references**

Confirm that `secretKeyRef` and `secretRef` use the correct names and keys.

**8. Check file permissions**

Ensure that the application process can read the mounted Secret files.

**9. Verify credential validity**

A Secret can be correctly mounted while containing an expired or invalid credential.

**10. Inspect recent events**

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

# 🗁 Common Secret Problems

| Problem | Possible Cause |
|---|---|
| Secret not found | Incorrect name or namespace |
| Container fails to start | Missing required Secret |
| Environment variable missing | Incorrect key reference |
| Secret file unavailable | Incorrect volume configuration |
| Application authentication fails | Invalid or expired credentials |
| Updated credential not applied | Running container still uses old environment |
| Mounted file remains unchanged | `subPath` mount or projection delay |
| Private registry image cannot be pulled | Incorrect registry credentials |
| TLS connection fails | Invalid certificate, key, or certificate chain |
| Access denied | Insufficient RBAC permissions |

# 🗁 Security Best Practices

* Never commit plaintext credentials to source control.
* Avoid storing confidential information in ConfigMaps.
* Enable encryption at rest for Secrets.
* Restrict Secret access using least-privilege RBAC.
* Avoid granting unnecessary `list` or `watch` permissions on Secrets.
* Use dedicated ServiceAccounts for workloads.
* Prefer external secret-management systems for complex production environments.
* Rotate credentials regularly according to organizational requirements.
* Protect encryption keys separately from the Kubernetes datastore.
* Use read-only Secret volume mounts where appropriate.
* Avoid exposing credentials through logs, command output, or debugging sessions.
* Use short-lived credentials when supported.
* Audit access to sensitive resources.
* Remove obsolete credentials and unused Secrets.
* Test credential rotation and recovery procedures.

# 🗁 Key Takeaways

* Kubernetes Secrets store sensitive configuration data.
* Secret values are represented using Base64 encoding by default, which is not encryption.
* Secrets can be created using YAML, literals, environment files, and files.
* Pods consume Secrets through environment variables and mounted volumes.
* Kubernetes supports specialized Secret types for TLS, SSH, registry authentication, and other use cases.
* Secrets are namespaced resources.
* Secret updates do not automatically change existing container environment variables.
* Immutable and versioned Secrets support controlled credential deployment.
* Encryption at rest and least-privilege RBAC are important security controls.
* External secret-management systems can provide centralized credential lifecycle management.
