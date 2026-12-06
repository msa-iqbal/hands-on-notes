# Kubernetes Service Accounts

A ServiceAccount is a Kubernetes identity used by processes running inside a cluster to authenticate when communicating with the Kubernetes API.

Applications, automation tools, controllers, and other workloads can use ServiceAccounts to interact with Kubernetes resources.

ServiceAccounts work together with Role-Based Access Control (RBAC) to provide controlled access to the Kubernetes API.

# 🗁 What Is a ServiceAccount?

A ServiceAccount represents an identity assigned to a workload.

For example, an application running inside a Pod may need to:

* Retrieve information about other Pods.
* Read Deployment status.
* Watch Kubernetes resources.
* Create or update selected resources.
* Communicate with the Kubernetes API.

Instead of using a human administrator's credentials, the application can use a dedicated ServiceAccount.

Every Kubernetes namespace has a default ServiceAccount named `default`.

Inspect ServiceAccounts:

```bash
kubectl get serviceaccounts
```

List ServiceAccounts across namespaces:

```bash
kubectl get serviceaccounts -A
```

# 🗁 Why ServiceAccounts Are Important

ServiceAccounts provide workload identity and support secure application-to-cluster communication.

Important benefits include:

* Separate identities for individual workloads.
* Controlled API access through RBAC.
* Reduced dependence on administrator credentials.
* Improved access auditing.
* Better automation security.
* Support for Kubernetes controllers and operators.
* Integration with external identity and cloud services.

A dedicated ServiceAccount makes it easier to understand which workload is accessing the Kubernetes API.

# 🗁 ServiceAccount Architecture

A ServiceAccount participates in the authentication and authorization process.

```mermaid
flowchart TD
    A["Application Inside Pod"] --> B["ServiceAccount Identity"]
    B --> C["Projected Token"]
    C --> D["Kubernetes API Server"]
    D --> E["Authentication"]
    E --> F["RBAC Authorization"]
    F --> G{"Permission Granted?"}
    G -->|"Yes"| H["API Request Allowed"]
    G -->|"No"| I["403 Forbidden"]
```

The ServiceAccount identifies the workload.

Its credentials authenticate the request, while RBAC determines which operations are permitted.

# 🗁 Default ServiceAccount

When a Pod does not specify a ServiceAccount, Kubernetes normally assigns the namespace's `default` ServiceAccount.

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
```

The Pod uses the `default` ServiceAccount in its namespace.

Inspect the ServiceAccount:

```bash
kubectl get serviceaccount default
```

Check the Pod specification:

```bash
kubectl get pod application-pod \
  -o jsonpath='{.spec.serviceAccountName}'
```

The default ServiceAccount usually has no additional permissions beyond those available to ordinary authenticated identities, unless administrators explicitly grant more permissions.

For applications requiring API access, a dedicated ServiceAccount is generally preferable.

# 🗁 Creating a ServiceAccount

Create a ServiceAccount using a YAML manifest.

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: application-service-account
  namespace: development
```

Apply the manifest:

```bash
kubectl apply -f service-account.yaml
```

Verify:

```bash
kubectl get serviceaccounts -n development
```

Inspect its configuration:

```bash
kubectl describe serviceaccount \
  application-service-account \
  -n development
```

A ServiceAccount is namespaced. A Pod can use only a ServiceAccount from its own namespace.

# 🗁 Using a ServiceAccount in a Pod

The `serviceAccountName` field assigns a ServiceAccount to a Pod.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: application-pod
  namespace: development

spec:
  serviceAccountName: application-service-account

  containers:
    - name: application
      image: nginx:alpine
```

Apply:

```bash
kubectl apply -f application-pod.yaml
```

Verify the assigned identity:

```bash
kubectl get pod application-pod \
  -n development \
  -o jsonpath='{.spec.serviceAccountName}'
```

The Pod's containers can use the credentials made available for that ServiceAccount, subject to the Pod's token configuration.

# 🗁 ServiceAccount Tokens

A ServiceAccount token is a credential used to authenticate requests to the Kubernetes API.

Modern Kubernetes versions commonly use short-lived, automatically rotating tokens provided through projected volumes.

These tokens are generally based on signed JWTs and contain identity-related claims.

A token can identify:

* The ServiceAccount name.
* The ServiceAccount namespace.
* The ServiceAccount UID.
* Its intended audience.
* Its expiration time.

The API server validates the token during authentication.

# 🗁 Projected ServiceAccount Tokens

Kubernetes normally provides a projected token volume to Pods when ServiceAccount token automounting is enabled.

A typical container can access the token at:

```text
/var/run/secrets/kubernetes.io/serviceaccount/token
```

The projected volume commonly also provides:

```text
/var/run/secrets/kubernetes.io/serviceaccount/
├── token
├── ca.crt
└── namespace
```

The token can be used by an application to authenticate with the Kubernetes API.

The token is periodically refreshed by Kubernetes.

Applications that read the token directly should handle file updates or use a supported Kubernetes client library that manages credential refresh.

# 🗁 Inspecting a ServiceAccount Token

Execute a command inside a Pod:

```bash
kubectl exec -n development application-pod -- \
  ls -la /var/run/secrets/kubernetes.io/serviceaccount/
```

Check the namespace:

```bash
kubectl exec -n development application-pod -- \
  cat /var/run/secrets/kubernetes.io/serviceaccount/namespace
```

Check whether the token file exists:

```bash
kubectl exec -n development application-pod -- \
  test -s /var/run/secrets/kubernetes.io/serviceaccount/token
```

The token itself is a sensitive credential. Avoid printing it into terminals, CI/CD logs, or shared debugging output.

# 🗁 Creating a ServiceAccount Token Manually

Kubernetes provides the `kubectl create token` command to request a ServiceAccount token.

Example:

```bash
kubectl create token application-service-account \
  -n development
```

Request a token with a specific audience:

```bash
kubectl create token application-service-account \
  -n development \
  --audience=https://kubernetes.default.svc
```

Request a token with a duration:

```bash
kubectl create token application-service-account \
  -n development \
  --duration=30m
```

The requested duration is a hint. The actual expiration may be determined by the API server's token configuration.

These tokens are useful for temporary authentication and automation.

# 🗁 TokenRequest API

The TokenRequest API creates time-limited ServiceAccount tokens.

It supports:

* Audience restrictions.
* Expiration requests.
* ServiceAccount identity.
* Optional Pod or Secret binding.

The API endpoint is:

```text
POST /api/v1/namespaces/{namespace}/serviceaccounts/{name}/token
```

Example request:

```yaml
apiVersion: authentication.k8s.io/v1
kind: TokenRequest

spec:
  audiences:
    - https://kubernetes.default.svc

  expirationSeconds: 1800
```

The response contains a token and its expiration information.

The TokenRequest API is preferred over creating manually managed long-lived ServiceAccount token Secrets for most use cases.

# 🗁 Legacy ServiceAccount Token Secrets

Older Kubernetes configurations commonly created long-lived token Secrets for ServiceAccounts.

Example:

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: application-token
  namespace: development
  annotations:
    kubernetes.io/service-account.name: application-service-account

type: kubernetes.io/service-account-token
```

Kubernetes may populate this Secret with ServiceAccount token data when the required controller functionality is enabled.

These legacy tokens do not have the same automatic expiration and rotation characteristics as modern projected tokens.

Avoid creating long-lived token Secrets unless a specific compatibility requirement justifies their use.

# 🗁 Assigning RBAC Permissions to a ServiceAccount

A ServiceAccount does not automatically receive administrative permissions.

RBAC resources determine what it can access.

Create a Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: pod-reader
  namespace: development

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs:
      - get
      - list
      - watch
```

Create a RoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: application-pod-reader
  namespace: development

subjects:
  - kind: ServiceAccount
    name: application-service-account
    namespace: development

roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply the resources:

```bash
kubectl apply -f pod-reader-role.yaml
kubectl apply -f application-role-binding.yaml
```

The ServiceAccount can now read Pods in the `development` namespace.

It cannot automatically access Pods in other namespaces or modify them.

# 🗁 Granting Cluster-Wide Permissions

A ServiceAccount can receive cluster-wide permissions through a ClusterRoleBinding.

Example ClusterRole:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole

metadata:
  name: node-reader

rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs:
      - get
      - list
      - watch
```

ClusterRoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding

metadata:
  name: application-node-reader

subjects:
  - kind: ServiceAccount
    name: application-service-account
    namespace: development

roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

This grants the ServiceAccount read access to Node resources across the cluster.

Cluster-wide permissions should be granted only when required.

# 🗁 Disabling Automatic Token Mounting

Not every Pod needs access to the Kubernetes API.

For workloads that do not need Kubernetes API credentials, automatic token mounting can be disabled.

Example at Pod level:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: isolated-application

spec:
  automountServiceAccountToken: false

  containers:
    - name: application
      image: nginx:alpine
```

It can also be disabled on a ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: isolated-service-account
  namespace: development

automountServiceAccountToken: false
```

The Pod-level setting takes precedence when explicitly specified.

Disabling automatic mounting reduces unnecessary exposure of API credentials.

# 🗁 Using a ServiceAccount with a Deployment

Production applications commonly use ServiceAccounts through Deployments.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: application
  namespace: development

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
      serviceAccountName: application-service-account

      containers:
        - name: application
          image: nginx:alpine

          ports:
            - containerPort: 80
```

The Deployment creates Pods that use the specified ServiceAccount.

Verify:

```bash
kubectl get pods -n development
```

Inspect the Pod:

```bash
kubectl get pod POD_NAME \
  -n development \
  -o yaml
```

Look for:

```yaml
spec:
  serviceAccountName: application-service-account
```

# 🗁 ServiceAccount Namespace Isolation

ServiceAccounts belong to individual namespaces.

For example:

```text
Cluster
│
├── development
│   └── application-service-account
│
├── staging
│   └── application-service-account
│
└── production
    └── application-service-account
```

Although the names are identical, these are separate ServiceAccount resources.

A Pod in `development` cannot directly use the ServiceAccount from `production`.

RBAC bindings also determine whether an identity can access resources outside its own namespace.

Namespace separation is useful for organizing identities, but it should be combined with appropriate authorization and cluster security controls.

# 🗁 ServiceAccount Identity Format

Kubernetes uses a standard username format for ServiceAccounts:

```text
system:serviceaccount:NAMESPACE:NAME
```

For example:

```text
system:serviceaccount:development:application-service-account
```

ServiceAccount groups commonly include:

```text
system:serviceaccounts
system:serviceaccounts:NAMESPACE
system:authenticated
```

These groups can be referenced in RBAC policies.

Example:

```yaml
subjects:
  - kind: Group
    name: system:serviceaccounts:development
    apiGroup: rbac.authorization.k8s.io
```

This targets authenticated ServiceAccounts belonging to the `development` namespace.

Granting permissions to an entire ServiceAccount group should be evaluated carefully because it affects every matching identity.

# 🗁 Accessing the Kubernetes API from a Pod

An application can communicate with the Kubernetes API using its ServiceAccount credentials.

Inside a typical cluster, the Kubernetes API Service is available through:

```text
https://kubernetes.default.svc
```

A container can access the API using its projected token and certificate authority file.

Example using `curl`:

```bash
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)

CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt

curl --cacert "$CA" \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api
```

The request is authenticated using the ServiceAccount token.

Whether a particular API operation succeeds depends on the RBAC permissions granted to that identity.

# 🗁 Verifying ServiceAccount Permissions

Use `kubectl auth can-i` to test permissions.

Check whether a ServiceAccount can list Pods:

```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:development:application-service-account \
  -n development
```

Check whether it can create Deployments:

```bash
kubectl auth can-i create deployments \
  --as=system:serviceaccount:development:application-service-account \
  -n development
```

List all permissions available to the identity:

```bash
kubectl auth can-i --list \
  --as=system:serviceaccount:development:application-service-account \
  -n development
```

The user executing these commands must have permission to impersonate the specified ServiceAccount.

# 🗁 ServiceAccount and External Cloud Identity

Applications sometimes need access to external cloud services.

Examples include:

* AWS S3.
* Google Cloud Storage.
* Azure Key Vault.
* Cloud databases.
* Container registries.
* External monitoring services.

A Kubernetes ServiceAccount can be associated with an external identity through a cloud-specific workload identity integration.

This allows applications to obtain narrowly scoped cloud credentials without embedding permanent cloud access keys in container images.

The exact configuration depends on the cloud provider and cluster distribution.

Examples include:

* AWS IAM Roles for Service Accounts (IRSA).
* Google Cloud Workload Identity Federation for GKE.
* Microsoft Entra Workload ID for AKS.

These integrations generally rely on trusted ServiceAccount identity tokens and external identity federation.

# 🗁 ServiceAccount Troubleshooting

**1. Check whether the ServiceAccount exists**

```bash
kubectl get serviceaccount application-service-account \
  -n development
```

**2. Inspect the Pod identity**

```bash
kubectl get pod POD_NAME \
  -n development \
  -o jsonpath='{.spec.serviceAccountName}'
```

**3. Check automatic token mounting**

```bash
kubectl get pod POD_NAME \
  -n development \
  -o jsonpath='{.spec.automountServiceAccountToken}'
```

Also inspect the ServiceAccount setting and any explicitly configured projected volumes.

**4. Inspect mounted credentials**

```bash
kubectl exec POD_NAME -n development -- \
  ls -la /var/run/secrets/kubernetes.io/serviceaccount/
```

**5. Verify RBAC permissions**

```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:development:application-service-account \
  -n development
```

**6. Inspect RoleBindings**

```bash
kubectl get rolebindings -n development
```

**7. Inspect ClusterRoleBindings**

```bash
kubectl get clusterrolebindings
```

**8. Check application logs**

```bash
kubectl logs POD_NAME -n development
```

**9. Check API authentication and authorization errors**

* `401 Unauthorized` generally indicates an authentication problem.
* `403 Forbidden` generally indicates an authorization problem.

**10. Check token expiration and refresh**

Applications using projected tokens must handle token rotation correctly.

# 🗁 Common ServiceAccount Problems

| Problem | Possible Cause |
|---|---|
| ServiceAccount not found | Incorrect name or namespace |
| Pod uses default identity | `serviceAccountName` not configured |
| Token file missing | Automatic mounting disabled or volume misconfigured |
| API returns 401 | Invalid, expired, or unsuitable token |
| API returns 403 | Missing RBAC permissions |
| Application cannot access another namespace | Insufficient authorization scope |
| Cloud API access fails | External identity integration misconfigured |
| Token stops working | Application does not handle token rotation |
| Excessive API access | ServiceAccount has overly broad RBAC permissions |

# 🗁 ServiceAccount Best Practices

* Create dedicated ServiceAccounts for workloads that need API access.
* Follow the principle of least privilege.
* Use RBAC to grant only necessary permissions.
* Disable automatic token mounting for workloads that do not need API access.
* Prefer short-lived projected tokens.
* Avoid manually managed long-lived token Secrets.
* Never embed ServiceAccount tokens in container images.
* Avoid sharing one highly privileged ServiceAccount across unrelated applications.
* Use separate identities for development, staging, and production workloads.
* Review RoleBindings and ClusterRoleBindings regularly.
* Use cloud workload identity integrations instead of permanent cloud credentials when supported.
* Ensure applications handle projected token rotation.
* Monitor authentication and authorization failures.
* Keep ServiceAccount manifests under version control.
* Avoid granting broad permissions to ServiceAccount groups.

# 🗁 Key Takeaways

* ServiceAccounts provide identities for Kubernetes workloads.
* Every namespace has a default ServiceAccount.
* Pods select their identity using `serviceAccountName`.
* ServiceAccount tokens authenticate workloads with the Kubernetes API.
* Modern Kubernetes commonly uses projected, short-lived tokens.
* RBAC determines what a ServiceAccount is allowed to do.
* ServiceAccounts are namespace-scoped.
* `automountServiceAccountToken: false` prevents unnecessary automatic token mounting.
* Cloud workload identity integrations can extend ServiceAccount identity to external services.
* Dedicated ServiceAccounts and least-privilege RBAC improve workload security.
