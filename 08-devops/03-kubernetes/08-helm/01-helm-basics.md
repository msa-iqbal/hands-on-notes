# Helm Basics

Helm is a package manager for Kubernetes that simplifies the installation, configuration, upgrading, and management of Kubernetes applications.

It allows developers and platform engineers to package Kubernetes resources into reusable units called **Charts**.

Instead of manually managing multiple Kubernetes YAML manifests, Helm provides a structured and repeatable deployment workflow.

# 🗁 What Is Helm?

Helm is commonly described as the package manager for Kubernetes.

It helps manage application deployments using reusable templates and configuration values.

A Helm Chart can contain Kubernetes resources such as:

* Deployments.
* Services.
* ConfigMaps.
* Secrets.
* Ingress resources.
* PersistentVolumeClaims.
* ServiceAccounts.
* NetworkPolicies.

Helm renders chart templates into Kubernetes manifests and submits them to the Kubernetes API server.

# 🗁 Why Helm Is Used

Managing Kubernetes applications manually can become complicated when applications require many resources or multiple deployment environments.

Helm addresses these challenges through reusable application packages and release management.

Important benefits include:

* Simplified application installation.
* Reusable deployment configurations.
* Environment-specific configuration.
* Versioned application packages.
* Upgrade and rollback support.
* Dependency management.
* Template-based Kubernetes manifests.
* Repeatable deployments.
* Easier application distribution.

# 🗁 Helm Architecture

Helm 3 uses a client-side architecture.

The Helm CLI communicates directly with the Kubernetes API server using the user's configured Kubernetes credentials.

```mermaid
flowchart TD
    A["Developer"] --> B["Helm CLI"]
    B --> C["Chart"]
    C --> D["Template Rendering"]
    D --> E["Kubernetes Manifests"]
    E --> F["Kubernetes API Server"]
    F --> G["Kubernetes Resources"]
    B --> H["Release Information"]
```

Important components:

| Component | Responsibility |
|---|---|
| Helm CLI | Executes Helm commands |
| Chart | Packages Kubernetes application resources |
| Templates | Define reusable Kubernetes manifests |
| Values | Provide configurable chart parameters |
| Release | Represents an installed chart instance |
| Repository | Distributes Helm charts |
| Kubernetes API Server | Receives and manages Kubernetes resources |

# 🗁 Helm 3 and Tiller

Helm 2 used a server-side component called Tiller.

Tiller operated inside the Kubernetes cluster and managed release operations.

Helm 3 removed Tiller and communicates directly with the Kubernetes API server.

Important differences:

| Helm 2 | Helm 3 |
|---|---|
| Used Tiller | No Tiller |
| Client-server architecture | Client-side architecture |
| Required Tiller RBAC configuration | Uses the user's Kubernetes credentials |
| Releases stored in Tiller-managed storage | Releases stored in Kubernetes Secrets by default |
| Older chart behavior | Improved chart and dependency management |

Helm 3 is the standard architecture used by modern Helm installations.

# 🗁 Helm Installation

Helm can be installed on Linux, macOS, and Windows.

**Linux installation**

On Debian-based Linux distributions, Helm can be installed using the official installation script:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Alternatively, install Helm using a supported package manager or download a release binary.

**macOS installation**

Using Homebrew:

```bash
brew install helm
```

**Windows installation**

Using Windows Package Manager:

```powershell
winget install Helm.Helm
```

Alternatively, use Chocolatey:

```powershell
choco install kubernetes-helm
```

# 🗁 Verify Helm Installation

Check the installed Helm version:

```bash
helm version
```

Example output:

```text
version.BuildInfo{
  Version:"v3.x.x",
  GitCommit:"...",
  GitTreeState:"clean",
  GoVersion:"..."
}
```

Display available Helm commands:

```bash
helm help
```

Display help for a specific command:

```bash
helm install --help
```

# 🗁 Helm and kubectl Integration

Helm uses Kubernetes configuration to determine which cluster and namespace to access.

Check the current Kubernetes context:

```bash
kubectl config current-context
```

List available contexts:

```bash
kubectl config get-contexts
```

Switch contexts:

```bash
kubectl config use-context CONTEXT_NAME
```

Check cluster connectivity:

```bash
kubectl cluster-info
```

Helm commands generally use the same kubeconfig configuration as `kubectl`.

You can specify a different kubeconfig file:

```bash
helm list \
  --kubeconfig /path/to/kubeconfig
```

# 🗁 Understanding Helm Charts

A Helm Chart is a collection of files that describes a Kubernetes application.

Charts provide reusable templates and configuration values.

A typical chart structure looks like this:

```text
my-chart/
├── Chart.yaml
├── values.yaml
├── charts/
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl
│   └── NOTES.txt
└── .helmignore
```

Important files and directories:

| File or Directory | Purpose |
|---|---|
| `Chart.yaml` | Chart metadata and dependencies |
| `values.yaml` | Default configuration values |
| `charts/` | Packaged chart dependencies |
| `templates/` | Kubernetes resource templates |
| `_helpers.tpl` | Reusable template definitions |
| `NOTES.txt` | Post-installation information |
| `.helmignore` | Excludes files from chart packaging |

# 🗁 Chart.yaml

The `Chart.yaml` file defines chart metadata.

Example:

```yaml
apiVersion: v2

name: my-chart

description: A Helm chart for a sample application

type: application

version: 1.0.0

appVersion: "2.5.0"
```

Important fields:

| Field | Description |
|---|---|
| `apiVersion` | Chart format version |
| `name` | Chart name |
| `description` | Chart description |
| `type` | Chart type |
| `version` | Chart package version |
| `appVersion` | Version of the packaged application |

Helm 3 charts normally use `apiVersion: v2`.

The chart `version` and application `appVersion` serve different purposes.

* `version` changes when the chart itself changes.
* `appVersion` describes the application version deployed by the chart.

# 🗁 values.yaml

The `values.yaml` file defines default configuration values for chart templates.

Example:

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 512Mi
```

Templates reference these values to generate Kubernetes manifests.

For example:

```yaml
replicas: {{ .Values.replicaCount }}
```

The template reads the `replicaCount` value from `values.yaml`.

# 🗁 Helm Repositories

A Helm repository is a location where Helm charts are distributed.

Repositories can be hosted publicly or privately.

Examples include:

* Artifact Hub.
* Bitnami chart repositories.
* Self-hosted Helm repositories.
* OCI-compatible container registries.

Add a repository:

```bash
helm repo add bitnami \
  https://charts.bitnami.com/bitnami
```

List configured repositories:

```bash
helm repo list
```

Update repository indexes:

```bash
helm repo update
```

Search for charts in configured repositories:

```bash
helm search repo nginx
```

Search Artifact Hub:

```bash
helm search hub nginx
```

Remove a repository:

```bash
helm repo remove bitnami
```

Repository search results help identify available charts and versions.

# 🗁 Installing a Helm Chart

The `helm install` command installs a chart and creates a release.

Basic syntax:

```bash
helm install RELEASE_NAME CHART
```

Example:

```bash
helm install web-server bitnami/nginx
```

This installs the NGINX chart and creates a release named `web-server`.

Install into a specific namespace:

```bash
helm install web-server bitnami/nginx \
  --namespace production \
  --create-namespace
```

Install a chart using custom values:

```bash
helm install web-server bitnami/nginx \
  --namespace production \
  --set replicaCount=3
```

Install using a values file:

```bash
helm install web-server bitnami/nginx \
  --namespace production \
  --values production-values.yaml
```

# 🗁 Helm Release

A release is an installed instance of a Helm Chart.

The same chart can be installed multiple times using different release names or namespaces.

Example:

```bash
helm install frontend ./my-chart \
  --namespace production

helm install backend ./my-chart \
  --namespace production
```

These commands create two separate releases from the same chart.

List releases in the current namespace:

```bash
helm list
```

List releases across all namespaces:

```bash
helm list --all-namespaces
```

List releases in a specific namespace:

```bash
helm list --namespace production
```

Include releases in other states:

```bash
helm list --all
```

# 🗁 Inspecting a Helm Release

Get release information:

```bash
helm status web-server \
  --namespace production
```

Display release history:

```bash
helm history web-server \
  --namespace production
```

Display the values associated with a release:

```bash
helm get values web-server \
  --namespace production
```

Display all computed values:

```bash
helm get values web-server \
  --namespace production \
  --all
```

Display the generated Kubernetes manifests:

```bash
helm get manifest web-server \
  --namespace production
```

Display release notes:

```bash
helm get notes web-server \
  --namespace production
```

# 🗁 Upgrading a Helm Release

The `helm upgrade` command updates an existing release.

Basic syntax:

```bash
helm upgrade RELEASE_NAME CHART
```

Example:

```bash
helm upgrade web-server bitnami/nginx \
  --namespace production
```

Upgrade using a values file:

```bash
helm upgrade web-server bitnami/nginx \
  --namespace production \
  --values production-values.yaml
```

Override a value:

```bash
helm upgrade web-server bitnami/nginx \
  --namespace production \
  --set replicaCount=4
```

Install if the release does not already exist:

```bash
helm upgrade --install web-server bitnami/nginx \
  --namespace production \
  --create-namespace
```

The `--install` option makes the command useful for repeatable deployment automation.

# 🗁 Rolling Back a Helm Release

Helm maintains release revisions.

The `helm rollback` command restores a previous revision.

Display revision history:

```bash
helm history web-server \
  --namespace production
```

Rollback to a specific revision:

```bash
helm rollback web-server 2 \
  --namespace production
```

Rollback to the previous revision:

```bash
helm rollback web-server 0 \
  --namespace production
```

A rollback creates a new release revision representing the restored configuration.

Helm rollback does not guarantee that external data or irreversible application changes are restored.

# 🗁 Uninstalling a Helm Release

The `helm uninstall` command removes an installed release.

Example:

```bash
helm uninstall web-server \
  --namespace production
```

This removes the release and its Helm-managed Kubernetes resources, subject to resource lifecycle behavior and special cases.

List releases after uninstalling:

```bash
helm list --namespace production
```

Uninstalling a release does not necessarily remove every external resource or persistent data associated with the application.

# 🗁 Rendering Templates Locally

The `helm template` command renders chart templates into Kubernetes YAML without installing the release.

Example:

```bash
helm template web-server ./my-chart
```

Render into a specific namespace:

```bash
helm template web-server ./my-chart \
  --namespace production
```

Use a custom values file:

```bash
helm template web-server ./my-chart \
  --values production-values.yaml
```

Override values:

```bash
helm template web-server ./my-chart \
  --set replicaCount=3
```

This command is useful for inspecting generated manifests before deployment.

# 🗁 Validating Helm Charts

The `helm lint` command checks a chart for common errors and potential problems.

Example:

```bash
helm lint ./my-chart
```

Validate a chart using custom values:

```bash
helm lint ./my-chart \
  --values production-values.yaml
```

Render templates and inspect the output:

```bash
helm template web-server ./my-chart
```

Validate rendered manifests against the Kubernetes API server without persisting them:

```bash
helm install web-server ./my-chart \
  --namespace production \
  --dry-run=server \
  --debug
```

Local linting and template rendering are useful checks, but they do not replace cluster-side validation.

# 🗁 Helm Dry Run

A dry run previews an operation without performing the normal installation or upgrade.

Install dry run:

```bash
helm install web-server ./my-chart \
  --namespace production \
  --dry-run \
  --debug
```

Upgrade dry run:

```bash
helm upgrade web-server ./my-chart \
  --namespace production \
  --dry-run \
  --debug
```

For server-side validation, use:

```bash
helm install web-server ./my-chart \
  --namespace production \
  --dry-run=server \
  --debug
```

Dry-run output may contain sensitive rendered values. Avoid sharing it publicly or exposing it in CI logs.

# 🗁 Setting Values with --set

The `--set` option overrides chart values directly from the command line.

Example:

```bash
helm install web-server ./my-chart \
  --set replicaCount=3 \
  --set service.type=LoadBalancer
```

Nested values use dot notation.

Multiple values can be provided:

```bash
helm upgrade web-server ./my-chart \
  --set replicaCount=4 \
  --set image.tag=2.0.0
```

For more complex values, Helm also supports options such as:

* `--set-string`
* `--set-file`
* `--set-json`

For extensive configuration, a dedicated values file is generally easier to maintain and review.

# 🗁 Helm Values Precedence

Helm combines default values with user-provided overrides.

A simplified precedence order, from lower to higher priority, is:

1. Chart default values.
2. Parent chart values for dependencies.
3. User-provided values files, in the order supplied.
4. Command-line value overrides such as `--set`.

Example:

```bash
helm upgrade web-server ./my-chart \
  --values common.yaml \
  --values production.yaml \
  --set replicaCount=5
```

Here, `production.yaml` overrides conflicting values from `common.yaml`, and `--set` has higher priority than both files.

# 🗁 Helm Upgrade and Value Reuse

During upgrades, Helm can use different strategies for handling previously supplied values.

By default, Helm computes values using the new chart defaults and the values supplied for the upgrade.

The `--reuse-values` option reuses the previous release's values as a base.

Example:

```bash
helm upgrade web-server ./my-chart \
  --reuse-values \
  --set replicaCount=5
```

Other relevant options include:

* `--reset-values`: Use chart defaults and the newly supplied overrides.
* `--reset-then-reuse-values`: Start with new chart defaults, then reuse previous release values and apply new overrides.

Choose the strategy deliberately because chart defaults and application configuration can change between versions.

# 🗁 Helm Dependencies

Charts can depend on other charts.

Dependencies are declared in `Chart.yaml`.

Example:

```yaml
apiVersion: v2

name: application-stack

version: 1.0.0

dependencies:
  - name: redis
    version: "20.x.x"
    repository: "https://charts.bitnami.com/bitnami"
```

Download and update dependencies:

```bash
helm dependency update ./application-stack
```

Build dependencies from the lock file:

```bash
helm dependency build ./application-stack
```

List chart dependencies:

```bash
helm dependency list ./application-stack
```

Dependencies are stored in the chart's `charts/` directory.

# 🗁 Helm OCI Registries

Helm supports distributing charts through OCI-compatible registries.

OCI chart repositories use registry paths rather than traditional Helm repository indexes.

Authenticate to a registry:

```bash
helm registry login registry.example.com
```

Pull a chart:

```bash
helm pull oci://registry.example.com/charts/my-chart \
  --version 1.0.0
```

Install a chart directly from an OCI registry:

```bash
helm install my-release \
  oci://registry.example.com/charts/my-chart \
  --version 1.0.0
```

Push a packaged chart:

```bash
helm package ./my-chart
```

```bash
helm push my-chart-1.0.0.tgz \
  oci://registry.example.com/charts
```

The registry authentication mechanism and access permissions must be configured appropriately.

# 🗁 Helm Release Storage

Helm 3 stores release information in Kubernetes Secrets by default.

These Secrets are commonly stored in the release namespace.

Inspect Helm-related Secrets:

```bash
kubectl get secrets -n production
```

Helm release Secrets commonly use labels such as:

```text
owner=helm
```

Inspect a release Secret:

```bash
kubectl get secrets -n production \
  -l owner=helm
```

Release storage can also be configured using alternative backends through Helm's storage driver settings.

Do not manually edit Helm release Secrets because doing so can corrupt release history or management operations.

# 🗁 Helm Best Practices

* Use Helm 3 for modern Kubernetes deployments.
* Keep chart definitions in version control.
* Separate chart versions from application versions.
* Use values files for environment-specific configuration.
* Prefer immutable application image tags or image digests.
* Validate charts using `helm lint`.
* Inspect rendered manifests before deployment.
* Use dry runs for upgrade planning.
* Maintain release history for rollback operations.
* Avoid storing plaintext credentials in chart values.
* Use Kubernetes Secrets or an external secrets-management solution.
* Pin dependency versions.
* Test chart upgrades between application releases.
* Use meaningful release names.
* Keep production configuration separate from development configuration.
* Review rendered manifests for security and resource settings.
* Avoid relying on implicit values when explicit configuration improves predictability.

# 🗁 Common Helm Commands

| Command | Purpose |
|---|---|
| `helm version` | Display Helm version |
| `helm help` | Display command help |
| `helm repo add` | Add a chart repository |
| `helm repo list` | List repositories |
| `helm repo update` | Update repository indexes |
| `helm search repo` | Search configured repositories |
| `helm create` | Create a new chart |
| `helm install` | Install a chart |
| `helm upgrade` | Upgrade a release |
| `helm rollback` | Roll back a release |
| `helm uninstall` | Uninstall a release |
| `helm list` | List releases |
| `helm status` | Inspect release status |
| `helm history` | Display release revisions |
| `helm get values` | Display release values |
| `helm get manifest` | Display generated manifests |
| `helm template` | Render chart templates |
| `helm lint` | Validate chart structure |
| `helm package` | Package a chart |
| `helm pull` | Download a chart |
| `helm dependency update` | Update chart dependencies |

# 🗁 Key Takeaways

* Helm is a package manager for Kubernetes.
* A Chart packages reusable Kubernetes application definitions.
* `Chart.yaml` contains chart metadata.
* `values.yaml` defines default configuration.
* Templates generate Kubernetes manifests.
* A Release represents an installed chart instance.
* Helm 3 does not require Tiller.
* Helm repositories and OCI registries distribute charts.
* `helm install` installs applications.
* `helm upgrade` updates releases.
* `helm rollback` restores previous revisions.
* `helm uninstall` removes releases.
* `helm template` renders manifests without installing them.
* `helm lint` checks chart structure and common errors.
* Values files make deployments configurable and repeatable.
