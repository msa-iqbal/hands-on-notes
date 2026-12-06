# Helm Templates

Helm Templates are reusable, dynamic templates that generate Kubernetes resource manifests using chart configuration values and release information.

They allow developers to define Kubernetes resources once and customize them for different applications, environments, and deployment configurations.

Helm uses the Go template language with additional functions from the Sprig library and Helm-specific template functions.

# 🗁 What Are Helm Templates?

Helm Templates are files stored in a chart's `templates/` directory.

They contain template expressions that Helm evaluates during chart rendering.

For example, a Deployment template can reference configurable values:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: {{ .Release.Name }}

spec:
  replicas: {{ .Values.replicaCount }}
```

The rendered manifest contains actual values instead of template expressions.

If the release name is `web-app` and `replicaCount` is `3`, Helm generates:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web-app

spec:
  replicas: 3
```

# 🗁 Template Directory Structure

A typical Helm chart contains multiple template files.

```text
my-app/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── ingress.yaml
    ├── serviceaccount.yaml
    ├── _helpers.tpl
    ├── NOTES.txt
    └── tests/
        └── connection-test.yaml
```

| File | Responsibility |
|---|---|
| `deployment.yaml` | Generates Deployment resources |
| `service.yaml` | Generates Service resources |
| `configmap.yaml` | Generates ConfigMaps |
| `ingress.yaml` | Generates Ingress resources |
| `serviceaccount.yaml` | Generates ServiceAccounts |
| `_helpers.tpl` | Defines reusable named templates |
| `NOTES.txt` | Displays release instructions |
| `tests/` | Contains Helm test resources |

Files beginning with an underscore are treated as partial templates and are not rendered directly as Kubernetes manifests.

# 🗁 Template Syntax

Helm templates use Go template delimiters:

```gotemplate
{{ expression }}
```

Example:

```gotemplate
{{ .Values.replicaCount }}
```

Template expressions can contain:

* Variables.
* Objects.
* Functions.
* Pipelines.
* Conditional statements.
* Loops.
* Named templates.
* Template actions.

Template expressions are evaluated before Helm sends the generated manifests to Kubernetes.

# 🗁 Built-in Template Objects

Helm provides built-in objects that expose chart and release information.

| Object | Description |
|---|---|
| `.Values` | User-provided and default chart values |
| `.Release` | Release information |
| `.Chart` | Chart metadata |
| `.Files` | Access to files packaged in the chart |
| `.Capabilities` | Kubernetes and API capabilities |
| `.Template` | Current template information |

Example:

```yaml
metadata:
  name: {{ .Release.Name }}

  namespace: {{ .Release.Namespace }}

  labels:
    chart-version: {{ .Chart.Version | quote }}
```

These objects allow templates to adapt to the deployment context.

# 🗁 Accessing Values

The `.Values` object accesses configuration from `values.yaml` and user-provided overrides.

Example `values.yaml`:

```yaml
replicaCount: 3

application:
  name: inventory
  environment: production

image:
  repository: nginx
  tag: "1.28"
```

Template:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}

  template:
    metadata:
      labels:
        app: {{ .Values.application.name | quote }}
        environment: {{ .Values.application.environment | quote }}

    spec:
      containers:
        - name: application
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

Nested values use dot notation.

For example:

```gotemplate
{{ .Values.application.name }}
```

# 🗁 Accessing Release Information

The `.Release` object exposes information about the current release.

Example:

```yaml
metadata:
  name: {{ .Release.Name }}-deployment

  namespace: {{ .Release.Namespace }}

  labels:
    release-revision: {{ .Release.Revision | quote }}
```

Important properties:

| Property | Description |
|---|---|
| `.Release.Name` | Release name |
| `.Release.Namespace` | Release namespace |
| `.Release.Revision` | Current release revision |
| `.Release.Service` | Release management service identifier |
| `.Release.IsInstall` | Whether the operation is an installation |
| `.Release.IsUpgrade` | Whether the operation is an upgrade |

Example conditional:

```gotemplate
{{- if .Release.IsInstall }}
# Installation-specific template logic
{{- end }}
```

# 🗁 Accessing Chart Metadata

The `.Chart` object provides information from `Chart.yaml`.

Example:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: {{ .Release.Name }}-metadata

data:
  chart-name: {{ .Chart.Name | quote }}
  chart-version: {{ .Chart.Version | quote }}
  app-version: {{ .Chart.AppVersion | quote }}
```

This is useful for including chart and application version information in generated resources.

# 🗁 Conditional Statements

Helm supports conditional rendering using `if`, `else if`, and `else`.

Example:

```gotemplate
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: {{ .Release.Name }}-ingress
{{- end }}
```

If `ingress.enabled` is true, Helm renders the Ingress resource.

Example with multiple branches:

```gotemplate
{{- if eq .Values.service.type "LoadBalancer" }}
type: LoadBalancer
{{- else if eq .Values.service.type "NodePort" }}
type: NodePort
{{- else }}
type: ClusterIP
{{- end }}
```

Conditional rendering is useful for optional resources and environment-specific configurations.

# 🗁 Understanding Truthiness

Go templates evaluate conditions using truthiness rules.

Values commonly treated as false include:

* Boolean `false`.
* Numeric zero.
* Empty strings.
* `nil`.
* Empty collections.

Example:

```gotemplate
{{- if .Values.metrics.enabled }}
apiVersion: v1
kind: Service
{{- end }}
```

Given:

```yaml
metrics:
  enabled: true
```

The template generates the resource.

For complex conditions, use explicit comparison functions such as `eq`, `ne`, `gt`, and `lt`.

# 🗁 Comparison Functions

Helm supports comparison functions for conditional logic.

| Function | Meaning |
|---|---|
| `eq` | Equal |
| `ne` | Not equal |
| `gt` | Greater than |
| `ge` | Greater than or equal |
| `lt` | Less than |
| `le` | Less than or equal |

Example:

```gotemplate
{{- if gt .Values.replicaCount 1 }}
strategy:
  type: RollingUpdate
{{- else }}
strategy:
  type: Recreate
{{- end }}
```

Comparison functions make template conditions more expressive.

# 🗁 Range Loops

The `range` action iterates over lists and maps.

Example values:

```yaml
extraEnv:
  - name: APP_ENV
    value: production

  - name: LOG_LEVEL
    value: info

  - name: FEATURE_FLAG
    value: enabled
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

  - name: FEATURE_FLAG
    value: "enabled"
```

# 🗁 Range with Index and Value

When iterating over a list, `range` can expose both the index and the current value.

Example:

```gotemplate
{{- range $index, $port := .Values.containerPorts }}
- name: port-{{ $index }}
  containerPort: {{ $port }}
{{- end }}
```

Values:

```yaml
containerPorts:
  - 8080
  - 8443
  - 9090
```

This produces three port entries.

For maps, `range` can expose the key and corresponding value:

```gotemplate
{{- range $key, $value := .Values.labels }}
{{ $key }}: {{ $value | quote }}
{{- end }}
```

# 🗁 Variables

Helm templates support variables using the `$` prefix.

Example:

```gotemplate
{{- $appName := .Values.application.name }}

metadata:
  name: {{ $appName }}
```

Variables help store intermediate values and reduce repeated expressions.

Another example:

```gotemplate
{{- $releaseName := .Release.Name }}
{{- $namespace := .Release.Namespace }}

metadata:
  name: {{ $releaseName }}
  namespace: {{ $namespace }}
```

# 🗁 Variable Scope

Variables have lexical scope.

A variable declared inside a block may not be available outside that block.

Example:

```gotemplate
{{- $root := . }}

{{- range .Values.services }}
apiVersion: v1
kind: Service

metadata:
  name: {{ .name }}
  namespace: {{ $root.Release.Namespace }}
{{- end }}
```

Inside `range`, the dot (`.`) changes to the current item.

The `$root` variable preserves access to the original root context.

Understanding scope is important when using nested loops and conditionals.

# 🗁 Understanding Dot Context

The dot (`.`) represents the current template context.

At the beginning of template rendering, it represents the root context.

Inside a `with` or `range` block, it can change.

Example:

```gotemplate
{{- with .Values.application }}

metadata:
  name: {{ .name }}
  environment: {{ .environment }}

{{- end }}
```

Inside the `with` block, `.` represents `.Values.application`.

Use `$` to access the original root context:

```gotemplate
{{- with .Values.application }}

metadata:
  name: {{ $.Release.Name }}-{{ .name }}

{{- end }}
```

This distinction is essential when working with nested template scopes.

# 🗁 With Statements

The `with` action changes the current context to a specified object.

Example values:

```yaml
application:
  name: inventory
  environment: production
```

Template:

```gotemplate
{{- with .Values.application }}

metadata:
  labels:
    app: {{ .name }}
    environment: {{ .environment }}

{{- end }}
```

The block executes only when the supplied value is non-empty.

`with` helps simplify access to nested configuration.

# 🗁 Named Templates

Named templates define reusable template fragments.

They are commonly stored in `_helpers.tpl`.

Example:

```gotemplate
{{- define "my-app.name" -}}
{{- .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}
```

Use the named template:

```yaml
metadata:
  name: {{ include "my-app.name" . }}
```

Named templates prevent duplicated logic across chart files.

# 🗁 include Function

The `include` function evaluates a named template and returns its output as a string.

Example:

```gotemplate
{{- define "my-app.labels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

Use it in a Kubernetes resource:

```yaml
metadata:
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
```

The `include` function is particularly useful because its output can be passed through other functions.

# 🗁 template Action

The `template` action also renders a named template.

Example:

```gotemplate
{{- define "my-app.name" -}}
{{ .Chart.Name }}
{{- end }}
```

Use it:

```gotemplate
metadata:
  name: {{ template "my-app.name" . }}
```

The main distinction is that `template` is an action, while `include` is a function.

`include` is generally more flexible because its output can be processed through pipelines such as `nindent`.

# 🗁 Building Helper Templates

A reusable `_helpers.tpl` file can define common naming and labeling conventions.

Example:

```gotemplate
{{/*
Return the application name.
*/}}
{{- define "my-app.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{/*
Return the fully qualified application name.
*/}}
{{- define "my-app.fullname" -}}
{{- if .Values.fullnameOverride -}}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- $name := default .Chart.Name .Values.nameOverride -}}
{{- if contains $name .Release.Name -}}
{{- .Release.Name | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- end -}}
{{- end -}}

{{/*
Return common application labels.
*/}}
{{- define "my-app.labels" -}}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" }}
app.kubernetes.io/name: {{ include "my-app.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end -}}
```

Use these helpers throughout the chart:

```yaml
metadata:
  name: {{ include "my-app.fullname" . }}

  labels:
    {{- include "my-app.labels" . | nindent 4 }}
```

Kubernetes label values must satisfy Kubernetes naming and length requirements. Helpers should normalize generated values where necessary.

# 🗁 Template Whitespace Control

Helm templates use whitespace trimming to control generated YAML formatting.

The following syntax trims whitespace to the left of an expression:

```gotemplate
{{- expression }}
```

The following syntax trims whitespace to the right:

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

Whitespace control helps avoid unnecessary blank lines.

Be careful with aggressive trimming because it can accidentally combine YAML lines and produce invalid output.

# 🗁 Template Functions

Helm provides many functions for transforming and processing values.

Common functions:

| Function | Purpose |
|---|---|
| `quote` | Converts a value into quoted string output |
| `squote` | Produces single-quoted string output |
| `default` | Provides a fallback value |
| `required` | Requires a non-empty value |
| `upper` | Converts text to uppercase |
| `lower` | Converts text to lowercase |
| `trim` | Removes surrounding whitespace |
| `replace` | Replaces matching text |
| `trunc` | Limits string length |
| `contains` | Checks whether a string contains another string |
| `printf` | Formats strings |
| `toYaml` | Converts structured data into YAML |
| `fromYaml` | Parses YAML text into an object |
| `toJson` | Converts data into JSON |
| `fromJson` | Parses JSON text |
| `nindent` | Adds a newline and indentation |
| `include` | Renders a named template |

Example:

```gotemplate
name: {{ .Values.application.name | lower | quote }}
```

# 🗁 Pipelines

Pipelines pass the output of one function into another.

Example:

```gotemplate
{{ .Values.application.name | upper | quote }}
```

The execution order is:

1. Read the application name.
2. Convert it to uppercase.
3. Quote the resulting string.

Another example:

```gotemplate
{{ .Values.image.repository | default "nginx" | quote }}
```

Pipelines make template expressions more readable and reusable.

# 🗁 Required Values

The `required` function enforces required configuration.

Example:

```gotemplate
image: {{ required "image.repository must be configured" .Values.image.repository | quote }}
```

If the value is missing or empty, Helm reports the provided error message during rendering.

This is useful for mandatory configuration such as:

* Image repositories.
* External service endpoints.
* Application identifiers.
* Required environment names.

# 🗁 Default Values

The `default` function provides a fallback when the supplied value is empty.

Example:

```gotemplate
replicas: {{ .Values.replicaCount | default 2 }}
```

Given:

```yaml
replicaCount: 0
```

The expression returns `2`, because numeric zero is considered empty by Helm's template semantics.

If zero is a valid configuration value, avoid relying on `default` for that field. Use explicit key-presence or comparison logic instead.

# 🗁 toYaml Function

The `toYaml` function converts an object or structured value into YAML text.

Example values:

```yaml
resources:
  requests:
    cpu: 200m
    memory: 256Mi

  limits:
    cpu: 500m
    memory: 512Mi
```

Template:

```yaml
resources:
  {{- toYaml .Values.resources | nindent 2 }}
```

This allows complex configuration to be inserted without manually writing every field.

# 🗁 nindent Function

The `nindent` function adds a newline followed by a specified number of spaces.

Example:

```gotemplate
resources:
  {{- toYaml .Values.resources | nindent 2 }}
```

If the resources object contains nested fields, `nindent` ensures that they are placed at the appropriate YAML indentation level.

The number passed to `nindent` must match the desired indentation in the generated document.

# 🗁 Template File Access

Helm provides the `.Files` object to access non-template files included in the chart.

Example chart structure:

```text
my-app/
├── values.yaml
├── config/
│   └── application.conf
└── templates/
    └── configmap.yaml
```

Read a file:

```gotemplate
{{ .Files.Get "config/application.conf" }}
```

Use it in a ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: {{ .Release.Name }}-config

data:
  application.conf: |
    {{- .Files.Get "config/application.conf" | nindent 4 }}
```

The file must be included in the chart package and must not be excluded by `.helmignore`.

The `.Files` object cannot access files inside the `templates/` directory or files outside the chart package.

# 🗁 ConfigMap Template Example

A ConfigMap template can generate configuration from chart values.

Example values:

```yaml
application:
  environment: production
  logLevel: info

  settings:
    cacheEnabled: true
    timeout: 30
```

Template:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: {{ include "my-app.fullname" . }}-config

data:
  APP_ENV: {{ .Values.application.environment | quote }}
  LOG_LEVEL: {{ .Values.application.logLevel | quote }}

  application.yaml: |
    cache:
      enabled: {{ .Values.application.settings.cacheEnabled }}

    timeout: {{ .Values.application.settings.timeout }}
```

This keeps application configuration separate from Kubernetes resource definitions.

# 🗁 Deployment Template Example

A reusable Deployment template:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: {{ include "my-app.fullname" . }}

  labels:
    {{- include "my-app.labels" . | nindent 4 }}

spec:
  replicas: {{ .Values.replicaCount }}

  selector:
    matchLabels:
      app.kubernetes.io/name: {{ include "my-app.name" . }}
      app.kubernetes.io/instance: {{ .Release.Name }}

  template:
    metadata:
      labels:
        app.kubernetes.io/name: {{ include "my-app.name" . }}
        app.kubernetes.io/instance: {{ .Release.Name }}

    spec:
      containers:
        - name: application

          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"

          imagePullPolicy: {{ .Values.image.pullPolicy }}

          ports:
            - name: http
              containerPort: {{ .Values.containerPort }}
              protocol: TCP

          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

The template uses chart values to generate a configurable Deployment.

# 🗁 Service Template Example

A Service template:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: {{ include "my-app.fullname" . }}

  labels:
    {{- include "my-app.labels" . | nindent 4 }}

spec:
  type: {{ .Values.service.type }}

  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: http
      protocol: TCP

  selector:
    app.kubernetes.io/name: {{ include "my-app.name" . }}
    app.kubernetes.io/instance: {{ .Release.Name }}
```

The Service type and port are configurable through `values.yaml`.

# 🗁 Kubernetes API Capabilities

The `.Capabilities` object exposes information about the Kubernetes cluster and available API versions.

Example:

```gotemplate
{{- if .Capabilities.APIVersions.Has "networking.k8s.io/v1/Ingress" }}
apiVersion: networking.k8s.io/v1
kind: Ingress
{{- end }}
```

Inspect the Kubernetes version:

```gotemplate
{{ .Capabilities.KubeVersion.Version }}
```

Inspect an API version:

```gotemplate
{{ .Capabilities.KubeVersion.GitVersion }}
```

Capabilities are useful when charts must support different Kubernetes versions or optional APIs.

Local template rendering can be supplied with simulated Kubernetes versions and API capabilities using Helm command-line options.

# 🗁 Template Debugging

Use `helm template` to render templates locally.

```bash
helm template web-app ./my-app
```

Render with custom values:

```bash
helm template web-app ./my-app \
  --values production.yaml
```

Enable debug output:

```bash
helm template web-app ./my-app \
  --debug
```

Inspect a specific template file:

```bash
helm template web-app ./my-app \
  --show-only templates/deployment.yaml
```

Run chart linting:

```bash
helm lint ./my-app
```

Perform server-side validation:

```bash
helm install web-app ./my-app \
  --namespace production \
  --dry-run=server \
  --debug
```

These commands help identify template syntax errors, invalid YAML, and Kubernetes API validation problems.

# 🗁 Common Template Errors

| Error | Cause | Solution |
|---|---|---|
| `nil pointer evaluating interface` | Accessing a missing nested value | Define defaults or validate required values |
| `wrong type for value` | Incorrect value type | Correct the values file |
| `unexpected EOF` | Missing template closing statement | Check `end` statements |
| `function not defined` | Invalid or unsupported function | Use a supported function |
| `YAML parse error` | Incorrect generated YAML | Inspect indentation and whitespace |
| `template not found` | Incorrect named template reference | Verify `define` and `include` names |
| `cannot evaluate field` | Incorrect context or scope | Check dot and variable scope |

# 🗁 Helm Template Best Practices

* Keep templates focused on individual Kubernetes resources.
* Store shared logic in `_helpers.tpl`.
* Use consistent naming conventions.
* Use `include` when template output needs additional processing.
* Prefer explicit configuration values over deeply nested template logic.
* Use `required` for mandatory configuration.
* Avoid using `default` where zero or false are valid values.
* Use `toYaml` and `nindent` for structured configuration.
* Keep YAML indentation consistent.
* Preserve root context using `$` when entering nested scopes.
* Validate generated manifests with `helm template`.
* Run `helm lint` regularly.
* Test templates with multiple values files.
* Avoid embedding secrets in generated manifests unnecessarily.
* Use Kubernetes labels consistently.
* Test templates against supported Kubernetes versions.

# 🗁 Key Takeaways

* Helm Templates generate Kubernetes manifests dynamically.
* Templates are stored in the `templates/` directory.
* `.Values` exposes chart configuration.
* `.Release` provides release information.
* `.Chart` provides chart metadata.
* `if`, `else`, `range`, and `with` control template rendering.
* Variables help preserve values and context.
* `_helpers.tpl` contains reusable named templates.
* `include` returns rendered template output as a string.
* Functions and pipelines transform template values.
* `toYaml` and `nindent` simplify structured YAML generation.
* `.Files` accesses files packaged in the chart.
* `.Capabilities` exposes Kubernetes version and API information.
* `helm template` renders manifests for inspection.
* `helm lint` detects common chart problems.
* Well-designed templates improve chart reusability and maintainability.
