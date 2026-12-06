# Kubernetes RBAC

Role-Based Access Control (RBAC) is a Kubernetes authorization mechanism that determines what users, groups, and service accounts are allowed to do within a cluster.

RBAC controls access to Kubernetes API resources through roles and role bindings.

It helps administrators enforce the principle of least privilege by granting identities only the permissions required to perform their tasks.

# 🗁 What Is RBAC?

RBAC stands for Role-Based Access Control.

It provides a structured way to define permissions and associate those permissions with identities.

For example:

* Developers may view Pods and Deployments.
* Application operators may restart Deployments.
* CI/CD service accounts may deploy applications.
* Cluster administrators may manage cluster-wide resources.

Without RBAC, granting excessive permissions can expose workloads, configuration, and cluster infrastructure to unnecessary risks.

# 🗁 Kubernetes Authorization Flow

Kubernetes uses an authorization process when an authenticated identity sends a request to the API server.

```mermaid
flowchart TD
    A["Client Request"] --> B["Authentication"]
    B --> C["Authenticated Identity"]
    C --> D["Authorization"]
    D --> E{"RBAC Evaluation"}
    E -->|"Allowed"| F["API Request Continues"]
    E -->|"Denied"| G["Forbidden Response"]
    F --> H["Admission Control"]
    H --> I["API Server Processes Request"]
```

The authentication process identifies the requester.

The authorization process determines whether the requester has permission to perform the requested operation.

RBAC is one of the authorization mechanisms supported by Kubernetes.

# 🗁 Core RBAC Components

Kubernetes RBAC uses four primary resource types:

| Resource | Purpose |
|---|---|
| Role | Defines permissions within a namespace |
| ClusterRole | Defines permissions at cluster scope or reusable namespace-level permissions |
| RoleBinding | Grants a Role or ClusterRole to subjects within a namespace |
| ClusterRoleBinding | Grants a ClusterRole across the cluster |

RBAC permissions are additive. Kubernetes RBAC does not provide explicit deny rules.

# 🗁 Subjects

A subject is an identity to which permissions can be granted.

Kubernetes supports three subject kinds:

**User**

Represents an authenticated human or external identity.

**Group**

Represents a collection of authenticated users.

**ServiceAccount**

Represents an identity used by workloads and applications running inside Kubernetes.

Example subjects:

```yaml
subjects:
  - kind: User
    name: developer@example.com
    apiGroup: rbac.authorization.k8s.io

  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io

  - kind: ServiceAccount
    name: deployment-bot
    namespace: development
```

Kubernetes does not maintain ordinary user accounts as native API objects. User and group identities are generally supplied through the cluster's authentication configuration.

ServiceAccounts are Kubernetes API resources.

# 🗁 Understanding Verbs

Verbs represent the operations an identity can perform on resources.

Common RBAC verbs include:

| Verb | Meaning |
|---|---|
| `get` | Retrieve a specific resource |
| `list` | List resources |
| `watch` | Watch resource changes |
| `create` | Create resources |
| `update` | Update existing resources |
| `patch` | Partially update resources |
| `delete` | Delete resources |
| `deletecollection` | Delete collections of resources |

Example:

```yaml
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

This rule allows the subject to retrieve, list, and watch Pods.

It does not allow the subject to create or delete Pods.

# 🗁 API Groups

Kubernetes API resources belong to API groups.

The `apiGroups` field identifies which API groups a rule applies to.

Common API groups include:

| API Group | Examples |
|---|---|
| Core API group (`""`) | Pods, Services, ConfigMaps, Secrets |
| `apps` | Deployments, StatefulSets, DaemonSets, ReplicaSets |
| `batch` | Jobs, CronJobs |
| `networking.k8s.io` | Ingresses, NetworkPolicies |
| `rbac.authorization.k8s.io` | Roles, RoleBindings, ClusterRoles |
| `storage.k8s.io` | StorageClasses, VolumeAttachments |

An empty string represents the core API group.

Example:

```yaml
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list"]
```

This rule grants read access to Deployments in the `apps` API group.

# 🗁 Resources and Subresources

The `resources` field specifies which Kubernetes resources a rule controls.

Examples:

```yaml
resources:
  - pods
  - services
  - configmaps
```

Kubernetes also exposes subresources.

Examples include:

* `pods/log`
* `pods/exec`
* `pods/status`
* `deployments/scale`

A permission for `pods` does not automatically grant permission to access every Pod subresource.

Example:

```yaml
rules:
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
```

This permits reading Pod logs, subject to the applicable namespace and binding.

# 🗁 What Is a Role?

A Role defines a set of permissions within a particular namespace.

It does not grant permissions by itself. A RoleBinding must associate the Role with one or more subjects.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: pod-reader
  namespace: development

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

This Role defines read-only access to Pods in the `development` namespace.

Apply it:

```bash
kubectl apply -f pod-reader-role.yaml
```

Inspect it:

```bash
kubectl get roles -n development
```

Display its rules:

```bash
kubectl describe role pod-reader -n development
```

# 🗁 What Is a RoleBinding?

A RoleBinding associates a Role or ClusterRole with one or more subjects within a namespace.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: developer-pod-reader
  namespace: development

subjects:
  - kind: User
    name: developer@example.com
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

This binding grants the user the permissions defined by `pod-reader` in the `development` namespace.

Apply it:

```bash
kubectl apply -f pod-reader-binding.yaml
```

Inspect RoleBindings:

```bash
kubectl get rolebindings -n development
```

Describe the binding:

```bash
kubectl describe rolebinding developer-pod-reader \
  -n development
```

# 🗁 Role and RoleBinding Relationship

A Role defines permissions.

A RoleBinding grants those permissions to subjects.

```mermaid
flowchart TD
    A["Role: pod-reader"] --> B["RoleBinding"]
    C["User: developer"] --> B
    B --> D["Permission in development Namespace"]
```

The RoleBinding does not copy or redefine the Role's rules. It references the Role through `roleRef`.

The `roleRef` is immutable after the RoleBinding is created. To change its referenced role, delete and recreate the binding.

# 🗁 What Is a ClusterRole?

A ClusterRole defines permissions at cluster scope or reusable permissions that can be granted within namespaces.

It is not restricted to one namespace.

ClusterRoles can grant access to:

* Cluster-scoped resources.
* Namespace-scoped resources across namespaces when used with a ClusterRoleBinding.
* Namespace-scoped resources within a specific namespace when referenced by a RoleBinding.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole

metadata:
  name: cluster-pod-reader

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Apply it:

```bash
kubectl apply -f cluster-pod-reader.yaml
```

Inspect ClusterRoles:

```bash
kubectl get clusterroles
```

Describe it:

```bash
kubectl describe clusterrole cluster-pod-reader
```

# 🗁 What Is a ClusterRoleBinding?

A ClusterRoleBinding associates a ClusterRole with subjects across the entire cluster.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding

metadata:
  name: cluster-pod-reader-binding

subjects:
  - kind: User
    name: cluster-auditor@example.com
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: ClusterRole
  name: cluster-pod-reader
  apiGroup: rbac.authorization.k8s.io
```

This binding grants the user read-only access to Pods across namespaces.

Apply it:

```bash
kubectl apply -f cluster-pod-reader-binding.yaml
```

Inspect ClusterRoleBindings:

```bash
kubectl get clusterrolebindings
```

A ClusterRoleBinding cannot reference an ordinary Role. Its `roleRef.kind` must be `ClusterRole`.

# 🗁 RoleBinding Versus ClusterRoleBinding

| Feature | RoleBinding | ClusterRoleBinding |
|---|---|---|
| Binding scope | One namespace | Cluster-wide |
| Can reference Role | Yes | No |
| Can reference ClusterRole | Yes | Yes |
| Grants cluster-scoped resource access | No | Yes, when permitted by the ClusterRole |
| Typical use | Namespace-specific permissions | Cluster-wide permissions |

A ClusterRole referenced by a RoleBinding is restricted to the namespace where the RoleBinding exists for namespace-scoped resources.

# 🗁 Granting Read-Only Pod Access

A common requirement is allowing developers to inspect Pods without modifying them.

Create a Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: pod-viewer
  namespace: development

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Create a RoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: developer-pod-viewer
  namespace: development

subjects:
  - kind: Group
    name: developers
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: Role
  name: pod-viewer
  apiGroup: rbac.authorization.k8s.io
```

Apply both resources:

```bash
kubectl apply -f pod-viewer-role.yaml
kubectl apply -f developer-pod-viewer-binding.yaml
```

The developers group can inspect Pods in `development` but cannot create, update, or delete them through these permissions.

# 🗁 Granting Deployment Management Permissions

Application operators may need to manage Deployments without receiving unrestricted cluster access.

Create a Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: deployment-manager
  namespace: production

rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
```

Create a RoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: deployment-operators
  namespace: production

subjects:
  - kind: Group
    name: application-operators
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: Role
  name: deployment-manager
  apiGroup: rbac.authorization.k8s.io
```

This grants the group permission to manage Deployment resources in `production`.

It does not grant permission to modify Pods directly or access Secrets.

Add only the additional permissions required by the actual operational workflow.

# 🗁 ServiceAccount-Based RBAC

ServiceAccounts provide identities for applications and automation running inside Kubernetes.

Create a ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount

metadata:
  name: deployment-bot
  namespace: development
```

Create a Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: deployment-reader
  namespace: development

rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch"]
```

Create a RoleBinding:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: deployment-bot-binding
  namespace: development

subjects:
  - kind: ServiceAccount
    name: deployment-bot
    namespace: development

roleRef:
  kind: Role
  name: deployment-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply the resources:

```bash
kubectl apply -f deployment-bot.yaml
kubectl apply -f deployment-reader.yaml
kubectl apply -f deployment-bot-binding.yaml
```

Assign the ServiceAccount to a Pod:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: automation-pod
  namespace: development

spec:
  serviceAccountName: deployment-bot

  containers:
    - name: automation
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
```

The Pod uses the `deployment-bot` identity when accessing the Kubernetes API through its ServiceAccount credentials.

Modern Kubernetes installations commonly use projected, short-lived ServiceAccount tokens rather than automatically creating long-lived token Secrets for every ServiceAccount.

# 🗁 Built-In ClusterRoles

Kubernetes provides several built-in ClusterRoles.

| ClusterRole | Purpose |
|---|---|
| `cluster-admin` | Unrestricted administrative access |
| `admin` | Broad namespace administration |
| `edit` | Read and modify most namespace resources |
| `view` | Read-only access to most namespace resources |

These roles provide convenient starting points, but their permissions may be broader than a particular application or user requires.

Inspect built-in roles:

```bash
kubectl get clusterroles
```

Inspect a specific role:

```bash
kubectl describe clusterrole view
```

Avoid granting `cluster-admin` unless unrestricted administrative access is genuinely necessary.

# 🗁 Aggregated ClusterRoles

Kubernetes supports ClusterRole aggregation.

An aggregated ClusterRole collects rules from other ClusterRoles selected by labels.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole

metadata:
  name: application-observer

aggregationRule:
  clusterRoleSelectors:
    - matchLabels:
        rbac.example.com/aggregate-to-observer: "true"

rules: []
```

A contributing ClusterRole:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole

metadata:
  name: pod-observer-rules
  labels:
    rbac.example.com/aggregate-to-observer: "true"

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

The Kubernetes controller manager automatically manages the aggregated rules.

This approach is useful when building reusable permission sets for platform teams or custom operators.

# 🗁 Resource Name Restrictions

RBAC can restrict certain permissions to specific resource names using `resourceNames`.

Example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: specific-config-reader
  namespace: development

rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["application-config"]
    verbs: ["get", "update", "patch"]
```

This rule limits the listed operations to the ConfigMap named `application-config`.

Important considerations:

* `resourceNames` restricts access to named resources.
* It does not provide general filtering for arbitrary list requests.
* A `list` or `watch` request using `resourceNames` must include an appropriate matching field selector.
* Not every API operation can be meaningfully restricted using resource names.

# 🗁 RBAC Wildcards

RBAC supports wildcards in API groups, resources, and verbs.

Example:

```yaml
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["*"]
```

This grants extremely broad permissions within the scope of the binding.

Wildcards can unintentionally grant access to resources and operations introduced by future Kubernetes versions or installed API extensions.

Prefer explicit API groups, resources, and verbs.

# 🗁 Inspecting RBAC Resources

List Roles:

```bash
kubectl get roles -A
```

List ClusterRoles:

```bash
kubectl get clusterroles
```

List RoleBindings:

```bash
kubectl get rolebindings -A
```

List ClusterRoleBindings:

```bash
kubectl get clusterrolebindings
```

Inspect a Role:

```bash
kubectl describe role pod-reader -n development
```

Inspect a RoleBinding:

```bash
kubectl describe rolebinding developer-pod-reader \
  -n development
```

Inspect a ClusterRole:

```bash
kubectl describe clusterrole cluster-pod-reader
```

Inspect a ClusterRoleBinding:

```bash
kubectl describe clusterrolebinding cluster-pod-reader-binding
```

# 🗁 Testing Permissions with kubectl auth can-i

The `kubectl auth can-i` command checks whether an identity is authorized to perform an operation.

Check the current identity:

```bash
kubectl auth can-i get pods -n development
```

Check whether the current identity can create Deployments:

```bash
kubectl auth can-i create deployments -n production
```

Check permissions for a user:

```bash
kubectl auth can-i list pods \
  --as=developer@example.com \
  -n development
```

Check permissions for a ServiceAccount:

```bash
kubectl auth can-i get deployments \
  --as=system:serviceaccount:development:deployment-bot \
  -n development
```

Check all permissions available to the current identity:

```bash
kubectl auth can-i --list -n development
```

Impersonation checks require the caller to have the appropriate impersonation permissions.

# 🗁 RBAC Troubleshooting

**1. Check the authenticated identity**

Confirm that the user or workload is authenticated as the expected identity.

**2. Check the namespace**

```bash
kubectl get namespace
```

Verify that the RoleBinding and target resource are in the expected namespace.

**3. Inspect the Role**

```bash
kubectl describe role pod-reader -n development
```

Confirm that the API group, resource, and verbs are correct.

**4. Inspect the RoleBinding**

```bash
kubectl describe rolebinding developer-pod-reader \
  -n development
```

Verify the subject and referenced role.

**5. Check the role reference**

Confirm that `roleRef.kind`, `roleRef.name`, and `roleRef.apiGroup` identify the intended RBAC resource.

**6. Test the permission**

```bash
kubectl auth can-i get pods -n development
```

**7. Check ServiceAccount identity**

```bash
kubectl get serviceaccount -n development
```

Verify the workload's `serviceAccountName`.

**8. Inspect cluster-wide bindings**

```bash
kubectl get clusterrolebindings
```

Check whether permissions are being granted through an unexpected ClusterRoleBinding.

**9. Review the API response**

An HTTP `403 Forbidden` response generally indicates that the request reached authorization but was not permitted.

An authentication failure, such as HTTP `401 Unauthorized`, is a different problem and should be investigated separately.

# 🗁 Common RBAC Mistakes

| Mistake | Result |
|---|---|
| Incorrect API group | Requested resource permission is not granted |
| Incorrect resource name | Rule does not match the target resource |
| Missing verb | Operation is denied |
| Role created in wrong namespace | Binding cannot use it as intended |
| RoleBinding references wrong role | Expected permissions are unavailable |
| ServiceAccount namespace mismatch | Workload identity does not match the binding |
| Using Role for cluster-scoped resources | Required cluster-level permissions are unavailable |
| Excessive wildcard permissions | Unnecessary access is granted |
| Assuming Role grants access automatically | No subject receives permissions without a binding |
| Forgetting subresource permissions | Operations such as reading Pod logs may fail |

# 🗁 RBAC Best Practices

* Follow the principle of least privilege.
* Grant only the API groups, resources, and verbs required.
* Prefer namespace-scoped Roles and RoleBindings when possible.
* Use dedicated ServiceAccounts for individual applications and automation tasks.
* Avoid using the default ServiceAccount for workloads requiring elevated permissions.
* Avoid granting `cluster-admin` to ordinary users or application workloads.
* Avoid wildcard permissions unless there is a well-understood requirement.
* Review RoleBindings and ClusterRoleBindings regularly.
* Separate human access from workload identities.
* Test permissions using `kubectl auth can-i`.
* Audit access to sensitive resources such as Secrets.
* Restrict access to sensitive subresources such as `pods/exec`.
* Use external identity providers and groups for centralized user authentication.
* Keep RBAC manifests under version control.
* Review permission changes as part of CI/CD processes.

# 🗁 Key Takeaways

* RBAC controls who can perform operations on Kubernetes API resources.
* Roles define namespace-scoped permissions.
* ClusterRoles define cluster-scoped or reusable permissions.
* RoleBindings grant permissions within a namespace.
* ClusterRoleBindings grant ClusterRole permissions cluster-wide.
* Subjects include users, groups, and ServiceAccounts.
* Verbs define permitted operations.
* API groups and resource names determine which resources are covered.
* Kubernetes RBAC permissions are additive.
* `kubectl auth can-i` helps verify authorization decisions.
* Least-privilege permissions reduce unnecessary access and improve cluster security.
