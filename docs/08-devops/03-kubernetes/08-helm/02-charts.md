# Helm Charts

Helm Charts are reusable packages that define, configure, and distribute Kubernetes applications.

A chart contains metadata, default configuration values, templates, and optional dependencies required to deploy an application.

Charts make Kubernetes deployments repeatable, configurable, version-controlled, and easier to maintain.

# 🗁 What Is a Helm Chart?

A Helm Chart is a collection of files that describes a related set of Kubernetes resources.

Instead of maintaining separate YAML manifests for every environment, a chart provides reusable templates that generate Kubernetes manifests using configurable values.

For example, a web application chart might generate:

* Deployment.
* Service.
* ConfigMap.
* Ingress.
* ServiceAccount.
* HorizontalPodAutoscaler.
* PersistentVolumeClaim.

A chart can be installed multiple times with different release names and configuration values.

# 🗁 Helm Chart Structure

A typical Helm Chart has the following structure:

```text
my-app/
├── Chart.yaml
├── Chart.lock
├── values.yaml
├── values.schema.json
├── charts/
│   └── redis-20.0.0.tgz
├── crds/
│   └── custom-resource.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── serviceaccount.yaml
│   ├── _helpers.tpl
│   ├── NOTES.txt
│   └── tests/
│       └── connection-test.yaml
└── .helmignore
```

Each component has a specific responsibility.

| File or Directory | Purpose |
|---|---|
| `Chart.yaml` | Chart metadata |
| `Chart.lock` | Locks resolved dependency versions |
| `values.yaml` | Default chart configuration |
| `values.schema.json` | Validates chart values |
| `charts/` | Contains chart dependencies |
| `crds/` | Contains CustomResourceDefinition manifests |
| `templates/` | Contains Kubernetes resource templates |
| `_helpers.tpl` | Contains reusable template definitions |
| `NOTES.txt` | Displays post-installation information |
| `templates/tests/` | Contains Helm test resources |
| `.helmignore` | Excludes files from chart packaging |

# 🗁 Creating a Helm Chart

Use `helm create` to generate a new chart structure.

```bash
helm create my-app
```

Helm creates a directory containing the initial chart files.

Inspect the generated structure:

```bash
tree my-app
```

If `tree` is unavailable:

```bash
find my-app -maxdepth 3 -type f
```

Move into the chart directory:

```bash
cd my-app
```

The generated chart includes example templates and default values that can be customized.

# 🗁 Chart.yaml Metadata

The `Chart.yaml` file describes the chart.

Example:

```yaml
apiVersion: v2

name: my-app

description: A Helm chart for deploying a web application

type: application

version: 1.0.0

appVersion: "2.5.0"

keywords:
  - kubernetes
  - web
  - application

maintainers:
  - name: Platform Team
    email: platform@example.com

home: https://example.com

sources:
  - https://github.com/example/my-app
```

Important metadata fields:

| Field | Description |
|---|---|
| `apiVersion` | Chart format version |
| `name` | Chart name |
| `description` | Chart description |
| `type` | `application` or `library` |
| `version` | Chart package version |
| `appVersion` | Application version |
| `keywords` | Searchable chart keywords |
| `maintainers` | Chart maintainers |
| `home` | Project homepage |
| `sources` | Source code locations |
| `dependencies` | Required charts |

The chart `version` is required for a valid chart package.

Use semantic versioning for chart versions:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

# 🗁 Application Charts and Library Charts

Helm supports two chart types.

**Application chart**

An application chart contains templates that generate deployable Kubernetes resources.

Example:

```yaml
apiVersion: v2

name: web-app

version: 1.0.0

type: application
```

**Library chart**

A library chart provides reusable template definitions for other charts.

It is not intended to be installed independently as an application.

Example:

```yaml
apiVersion: v2

name: common-library

version: 1.0.0

type: library
```

Library charts help share common naming conventions, labels, annotations, and template logic across multiple charts.

# 🗁 Understanding values.yaml

The `values.yaml` file defines default configuration values.

Example:

```yaml
replicaCount: 2

nameOverride: ""

fullnameOverride: ""

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  className: ""
  hosts:
    - host: example.local
      paths:
        - path: /
          pathType: Prefix

resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 512Mi
```

Templates reference these values using the `.Values` object.

For example:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

The rendered Deployment receives the configured replica count.

# 🗁 Customizing Values

Chart users can override default values without modifying the chart itself.

Create a custom values file:

```yaml
replicaCount: 4

image:
  repository: nginx
  tag: "1.28"

service:
  type: LoadBalancer
  port: 80
```

Install the chart:

```bash
helm install web-app ./my-app \
  --values production.yaml
```

The custom configuration overrides the corresponding defaults.

Multiple values files can be supplied:

```bash
helm install web-app ./my-app \
  --values common.yaml \
  --values production.yaml
```

When the same key appears in multiple files, the later file takes precedence.

# 🗁 Template Directory

The `templates/` directory contains Go-template-based files that Helm renders into Kubernetes manifests.

Example structure:

```text
templates/
├── deployment.yaml
├── service.yaml
├── ingress.yaml
├── configmap.yaml
├── serviceaccount.yaml
├── _helpers.tpl
└── NOTES.txt
```

Templates can reference:

* Chart metadata.
* Release metadata.
* User-provided values.
* Built-in template objects.
* Template functions.
* Named template definitions.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: {{ .Release.Name }}

spec:
  replicas: {{ .Values.replicaCount }}

  selector:
    matchLabels:
      app: {{ .Release.Name }}

  template:
    metadata:
      labels:
        app: {{ .Release.Name }}

    spec:
      containers:
        - name: nginx
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

# 🗁 Built-in Template Objects

Helm provides built-in objects that expose chart, release, and configuration information.

| Object | Description |
|---|---|
| `.Values` | User-configurable chart values |
| `.Release` | Release information |
| `.Chart` | Chart metadata |
| `.Files` | Access to files packaged in a chart |
| `.Capabilities` | Kubernetes and API capabilities |
| `.Template` | Information about the current template |

Examples:

```yaml
metadata:
  name: {{ .Release.Name }}
```

```yaml
metadata:
  namespace: {{ .Release.Namespace }}
```

```yaml
metadata:
  labels:
    chart-version: {{ .Chart.Version | quote }}
```

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

These objects help generate environment-aware Kubernetes manifests.

# 🗁 Understanding Release Objects

The `.Release` object provides information about an installed release.

Important properties include:

| Property | Description |
|---|---|
| `.Release.Name` | Release name |
| `.Release.Namespace` | Release namespace |
| `.Release.Service` | Helm release management service identifier |
| `.Release.IsInstall` | Whether the operation is an installation |
| `.Release.IsUpgrade` | Whether the operation is an upgrade |
| `.Release.Revision` | Release revision number |

Example:

```yaml
metadata:
  name: {{ .Release.Name }}-deployment

  namespace: {{ .Release.Namespace }}

  annotations:
    release-revision: {{ .Release.Revision | quote }}
```

These properties allow templates to adapt to different release instances.

# 🗁 Named Templates

Named templates are reusable template definitions.

They are commonly stored in `_helpers.tpl`.

Example:

```gotemplate
{{- define "my-app.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" -}}
{{- end -}}
```

Use the named template in another template:

```yaml
metadata:
  name: {{ include "my-app.name" . }}
```

The `include` function evaluates a named template and returns its output as a string.

Named templates help avoid duplicated template logic.

# 🗁 Template Whitespace Control

Helm templates support whitespace trimming.

The following syntax trims whitespace:

```gotemplate
{{- expression }}
```

The following syntax trims trailing whitespace:

```gotemplate
{{ expression -}}
```

Example:

```gotemplate
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
{{- end }}
```

Whitespace control helps produce clean YAML output.

Use it carefully because incorrect trimming can combine YAML lines and produce invalid manifests.

# 🗁 Conditional Template Rendering

Helm supports conditional statements using `if` and `else`.

Example:

```gotemplate
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: {{ .Release.Name }}-ingress
{{- end }}
```

The Ingress resource is generated only when:

```yaml
ingress:
  enabled: true
```

Conditional rendering is useful for optional application components.

# 🗁 Range Loops in Templates

The `range` action iterates over lists and maps.

Example values:

```yaml
extraEnv:
  - name: APP_ENV
    value: production

  - name: LOG_LEVEL
    value: info
```

Template:

```gotemplate
env:
{{- range .Values.extraEnv }}
  - name: {{ .name }}
    value: {{ .value | quote }}
{{- end }}
```

Rendered output:

```yaml
env:
  - name: APP_ENV
    value: "production"

  - name: LOG_LEVEL
    value: "info"
```

This allows repeated Kubernetes configuration entries to be generated dynamically.

# 🗁 Template Functions and Pipelines

Helm provides many functions for manipulating values.

Common examples:

| Function | Purpose |
|---|---|
| `quote` | Adds quotes around a string |
| `default` | Provides a fallback value |
| `required` | Requires a value to be provided |
| `upper` | Converts text to uppercase |
| `lower` | Converts text to lowercase |
| `trim` | Removes surrounding whitespace |
| `replace` | Replaces text |
| `trunc` | Limits string length |
| `toYaml` | Converts a value into YAML |
| `nindent` | Adds indentation and a newline |
| `include` | Renders a named template |

Example:

```gotemplate
image: {{ .Values.image.repository | quote }}
```

Use multiple functions in a pipeline:

```gotemplate
name: {{ .Values.applicationName | lower | quote }}
```

Example with YAML conversion:

```gotemplate
resources:
  {{- toYaml .Values.resources | nindent 2 }}
```

# 🗁 Template Validation

Validate chart structure:

```bash
helm lint ./my-app
```

Render templates locally:

```bash
helm template web-app ./my-app
```

Render using custom values:

```bash
helm template web-app ./my-app \
  --values production.yaml
```

Inspect generated manifests:

```bash
helm template web-app ./my-app \
  --debug
```

Server-side validation:

```bash
helm install web-app ./my-app \
  --namespace production \
  --create-namespace \
  --dry-run=server \
  --debug
```

# 🗁 Chart Dependencies

A chart can include other charts as dependencies.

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

  - name: postgresql
    version: "16.x.x"
    repository: "https://charts.bitnami.com/bitnami"
```

Download dependencies:

```bash
helm dependency update ./application-stack
```

Build dependencies using the lock file:

```bash
helm dependency build ./application-stack
```

List dependencies:

```bash
helm dependency list ./application-stack
```

Dependency versions should be selected deliberately and reviewed before production deployment.

# 🗁 Chart Versioning

Helm charts use semantic versioning.

A version follows this structure:

```text
MAJOR.MINOR.PATCH
```

Examples:

| Version | Meaning |
|---|---|
| `1.0.0` | Initial stable release |
| `1.1.0` | Backward-compatible feature addition |
| `1.1.1` | Backward-compatible bug fix |
| `2.0.0` | Breaking chart changes |

The chart version is defined in `Chart.yaml`.

Example:

```yaml
version: 2.1.0

appVersion: "3.4.0"
```

A chart version can change independently of the application version.

# 🗁 Packaging a Chart

The `helm package` command packages a chart into a compressed archive.

Example:

```bash
helm package ./my-app
```

Output:

```text
my-app-1.0.0.tgz
```

Package into a specific directory:

```bash
helm package ./my-app \
  --destination ./dist
```

The archive can be distributed through a Helm repository or an OCI-compatible registry.

# 🗁 Inspecting Chart Information

Display chart metadata:

```bash
helm show chart ./my-app
```

Display default values:

```bash
helm show values ./my-app
```

Display chart README and other information:

```bash
helm show readme ./my-app
```

Display chart contents:

```bash
helm show all ./my-app
```

These commands are useful when evaluating a chart before installing it.

# 🗁 Chart Values Schema

A chart can include `values.schema.json` to validate user-provided configuration.

Example:

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "replicaCount": {
      "type": "integer",
      "minimum": 1
    },
    "image": {
      "type": "object",
      "properties": {
        "repository": {
          "type": "string"
        },
        "tag": {
          "type": "string"
        }
      },
      "required": [
        "repository",
        "tag"
      ]
    }
  },
  "required": [
    "replicaCount",
    "image"
  ]
}
```

Schema validation helps prevent invalid configuration from reaching template rendering.

For example, setting `replicaCount` to a string instead of an integer can cause validation to fail.

# 🗁 Chart CRDs

Charts can include CustomResourceDefinitions (CRDs) in the `crds/` directory.

Example:

```text
my-app/
├── Chart.yaml
├── values.yaml
├── crds/
│   └── custom-resource-definition.yaml
└── templates/
    └── deployment.yaml
```

Helm installs CRDs from this directory before rendering and installing the chart's normal templates.

Important CRD behavior:

* CRDs in `crds/` are installed when the chart is installed.
* Helm does not template files in `crds/`.
* Helm does not upgrade or delete these CRDs as part of normal chart lifecycle management.
* CRD lifecycle and compatibility should be managed carefully.

This is important when packaging operators and applications that introduce custom Kubernetes resource types.

# 🗁 Helm Chart Testing

Charts should be tested before being distributed or deployed.

Useful validation commands:

```bash
helm lint ./my-app
```

```bash
helm template test-release ./my-app
```

```bash
helm install test-release ./my-app \
  --dry-run=server \
  --debug
```

Helm also supports release tests using Kubernetes resources annotated with the test hook.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: "{{ .Release.Name }}-test"
  annotations:
    "helm.sh/hook": test

spec:
  restartPolicy: Never

  containers:
    - name: test
      image: busybox:1.36

      command:
        - sh
        - -c
        - "wget -qO- http://web-service:80"
```

Run chart tests after installation:

```bash
helm test web-app \
  --namespace production
```

Test resources should verify meaningful application behavior rather than merely confirming that a Pod exists.

# 🗁 Helm Chart Security

Charts can introduce security risks if their templates or default values are poorly designed.

Important practices:

* Avoid hardcoding passwords and tokens in chart files.
* Do not commit sensitive values to version control.
* Use secure image sources.
* Prefer immutable image references.
* Configure Pod security contexts.
* Define resource requests and limits.
* Avoid unnecessary privileged containers.
* Apply appropriate RBAC permissions.
* Validate chart dependencies.
* Review templates before installation.
* Validate generated manifests against security policies.
* Restrict access to private chart repositories.

Helm charts should be treated as deployable infrastructure code and reviewed accordingly.

# 🗁 Helm Chart Best Practices

* Keep charts focused on a single application or related application stack.
* Use meaningful chart names and descriptions.
* Follow semantic versioning.
* Keep `Chart.yaml` metadata accurate.
* Provide sensible defaults in `values.yaml`.
* Document configurable values.
* Use `values.schema.json` for configuration validation.
* Reuse common template definitions.
* Use consistent Kubernetes labels and annotations.
* Avoid unnecessary template complexity.
* Pin chart dependencies.
* Maintain a dependency lock file.
* Test chart installation and upgrades.
* Keep secrets outside ordinary chart configuration files.
* Validate rendered YAML before deployment.
* Version-control chart source code.
* Maintain backward compatibility when possible.

# 🗁 Key Takeaways

* A Helm Chart packages Kubernetes application definitions.
* `Chart.yaml` defines chart metadata.
* `values.yaml` contains default configuration.
* `templates/` contains reusable Kubernetes manifests.
* `_helpers.tpl` stores reusable named templates.
* `charts/` contains dependencies.
* `crds/` contains CustomResourceDefinitions.
* `values.schema.json` validates chart configuration.
* Helm uses Go templates and template functions.
* `helm create` generates a chart structure.
* `helm lint` validates chart structure.
* `helm template` renders Kubernetes manifests.
* `helm package` creates a distributable chart archive.
* Chart versioning and application versioning are independent.
* Well-designed charts make Kubernetes deployments reusable and maintainable.
