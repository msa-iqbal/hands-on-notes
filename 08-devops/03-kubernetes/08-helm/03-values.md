# Helm Values

Helm Values are configuration parameters used to customize Helm Charts without modifying their templates.

They allow the same chart to be deployed with different configurations across development, staging, and production environments.

Values make Helm charts flexible, reusable, and easier to maintain.

# 🗁 What Are Helm Values?

Helm Values are key-value configuration data supplied to chart templates during rendering.

A chart defines default values in its `values.yaml` file.

Users can override those defaults through:

* Custom values files.
* The `--set` option.
* The `--set-string` option.
* The `--set-file` option.
* The `--set-json` option.
* Parent chart configuration for dependencies.

Helm combines these inputs and exposes the resulting configuration through the `.Values` template object.

# 🗁 How Helm Values Work

The basic configuration flow is:

```mermaid id="v9a2cm"
flowchart TD
    A["Chart values.yaml"] --> D["Helm Values"]
    B["Custom Values Files"] --> D
    C["Command-line Overrides"] --> D
    D --> E["Template Rendering"]
    E --> F["Kubernetes Manifests"]
    F --> G["Kubernetes API Server"]
```

For example, a chart may define:

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
```

A custom values file can override the configuration:

```yaml
replicaCount: 5

image:
  tag: "1.28"
```

The rendered manifests use five replicas and the image tag `1.28`.

The repository remains `nginx` because it was not overridden.

# 🗁 Understanding values.yaml

The `values.yaml` file contains the chart's default configuration.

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

resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 512Mi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

Values can represent:

* Strings.
* Integers.
* Floating-point numbers.
* Booleans.
* Lists.
* Maps.
* Nested objects.
* Null values.

Well-structured values make charts easier to configure and understand.

# 🗁 Accessing Values in Templates

Templates access configuration through `.Values`.

Example values:

```yaml
replicaCount: 3
```

Template:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

Rendered output:

```yaml
spec:
  replicas: 3
```

For nested values:

```yaml
image:
  repository: nginx
  tag: "1.28"
```

Template:

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

Rendered output:

```yaml
image: "nginx:1.28"
```

# 🗁 Nested Values

Nested values organize related configuration under common keys.

Example:

```yaml
database:
  host: postgres.production.svc.cluster.local
  port: 5432

  credentials:
    username: application
    password: ""

  connection:
    maxConnections: 100
    timeout: 30
```

Access nested properties using dot notation:

```gotemplate
{{ .Values.database.host }}
```

```gotemplate
{{ .Values.database.credentials.username }}
```

```gotemplate
{{ .Values.database.connection.maxConnections }}
```

Nested configuration improves readability and reduces naming conflicts.

# 🗁 Overriding Values with --set

The `--set` option overrides values directly from the command line.

Example:

```bash
helm install web-app ./my-chart \
  --set replicaCount=4
```

Override multiple values:

```bash
helm install web-app ./my-chart \
  --set replicaCount=4 \
  --set image.tag=2.0.0 \
  --set service.type=LoadBalancer
```

Nested values use dot notation.

This approach is convenient for a small number of simple overrides.

For extensive configuration, use a dedicated values file.

# 🗁 Overriding Values with --values

The `--values` option loads configuration from a YAML file.

Example `production.yaml`:

```yaml
replicaCount: 5

image:
  repository: nginx
  tag: "1.28"

service:
  type: LoadBalancer
  port: 80
```

Install the chart:

```bash
helm install web-app ./my-chart \
  --namespace production \
  --create-namespace \
  --values production.yaml
```

Upgrade an existing release:

```bash
helm upgrade web-app ./my-chart \
  --namespace production \
  --values production.yaml
```

This approach is recommended for environment-specific configuration because values can be reviewed and version-controlled.

# 🗁 Multiple Values Files

Helm supports multiple values files in one command.

Example:

```bash
helm upgrade --install web-app ./my-chart \
  --values common.yaml \
  --values production.yaml
```

Helm merges the files in the order supplied.

The later file takes precedence when the same configuration key appears in multiple files.

Example `common.yaml`:

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"

service:
  type: ClusterIP
```

Example `production.yaml`:

```yaml
replicaCount: 5

image:
  tag: "1.28"
```

Effective configuration:

```yaml
replicaCount: 5

image:
  repository: nginx
  tag: "1.28"

service:
  type: ClusterIP
```

This allows shared defaults and environment-specific overrides to be maintained separately.

# 🗁 Helm Values Precedence

Helm applies configuration according to a precedence order.

For an installation or upgrade, a simplified order from lower to higher priority is:

1. Chart default values.
2. Parent chart values for dependencies.
3. User-provided values files, in command-line order.
4. Command-line overrides.

Example:

```bash
helm upgrade --install web-app ./my-chart \
  --values common.yaml \
  --values production.yaml \
  --set replicaCount=6
```

The effective `replicaCount` is `6`.

Command-line overrides take precedence over conflicting values from the supplied files.

# 🗁 Using --set-string

The `--set-string` option forces a value to be interpreted as a string.

Example:

```bash
helm install web-app ./my-chart \
  --set-string application.version=2026
```

Without `--set-string`, Helm may interpret a numeric-looking value as a number.

This option is useful for:

* Version identifiers.
* Numeric-looking account IDs.
* Codes with leading zeros.
* Configuration values that must remain strings.

Example:

```bash
helm install web-app ./my-chart \
  --set-string application.code=00125
```

The resulting value remains the string `"00125"`.

# 🗁 Using --set-file

The `--set-file` option loads a value from a local file.

Example:

```bash
helm install web-app ./my-chart \
  --set-file application.config=./application.conf
```

The contents of `application.conf` become the value of `application.config`.

A chart can use this value in a ConfigMap template:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: application-config

data:
  application.conf: |
    {{- .Values.application.config | nindent 4 }}
```

This is useful for injecting larger configuration files into templates.

Do not use this mechanism as a substitute for a secure secrets-management system.

# 🗁 Using --set-json

The `--set-json` option accepts JSON-formatted values.

Example:

```bash
helm install web-app ./my-chart \
  --set-json='resources={"requests":{"cpu":"200m","memory":"256Mi"}}'
```

It can also override arrays:

```bash
helm install web-app ./my-chart \
  --set-json='extraPorts=[{"name":"http","port":80},{"name":"https","port":443}]'
```

This is useful when automation systems need to supply structured configuration.

# 🗁 Resetting and Reusing Values During Upgrades

Helm provides options to control how previous release values are handled during upgrades.

**Default behavior**

Without special flags, Helm computes values using the new chart defaults and the values supplied for the upgrade.

**Reuse previous values**

```bash
helm upgrade web-app ./my-chart \
  --reuse-values
```

This reuses the previous release's values as the base for the upgrade.

**Reset to chart defaults**

```bash
helm upgrade web-app ./my-chart \
  --reset-values
```

This uses the new chart defaults together with the newly supplied overrides.

**Reset and then reuse previous values**

```bash
helm upgrade web-app ./my-chart \
  --reset-then-reuse-values
```

This starts with the new chart defaults, then applies previous release values and new overrides.

Choose the strategy carefully when chart defaults change between versions.

# 🗁 Inspecting Effective Values

Use `helm get values` to inspect values associated with an installed release.

Example:

```bash
helm get values web-app \
  --namespace production
```

Display all computed values, including chart defaults:

```bash
helm get values web-app \
  --namespace production \
  --all
```

The `--all` option helps identify the complete configuration used by a release.

Use these commands when investigating unexpected application behavior or configuration differences.

# 🗁 Values During Template Rendering

The `helm template` command renders chart templates using supplied values.

Example:

```bash
helm template web-app ./my-chart \
  --values production.yaml
```

Override a value:

```bash
helm template web-app ./my-chart \
  --set replicaCount=5
```

Combine both methods:

```bash
helm template web-app ./my-chart \
  --values production.yaml \
  --set image.tag=2.0.0
```

Inspect the resulting Kubernetes YAML before deploying it.

# 🗁 Default Function

The `default` function provides a fallback value when a value is empty or otherwise considered empty by Helm's template engine.

Example:

```gotemplate
replicas: {{ .Values.replicaCount | default 2 }}
```

If `replicaCount` is empty or zero, the expression can return `2`.

This behavior matters because numeric zero is considered empty by the function.

If zero is a valid configuration value, use an explicit key-presence or validation strategy instead of relying on `default`.

# 🗁 Required Function

The `required` function forces a value to be provided.

Example:

```gotemplate
image: {{ required "image.repository is required" .Values.image.repository }}
```

If the required value is missing or empty, Helm reports the supplied error message during rendering.

This is useful for configuration that must be explicitly provided.

Example:

```yaml
database:
  host: ""
```

Template:

```gotemplate
host: {{ required "database.host must be configured" .Values.database.host | quote }}
```

# 🗁 Quoting Values

The `quote` function converts a value into a quoted string representation.

Example:

```gotemplate
metadata:
  annotations:
    application-version: {{ .Values.application.version | quote }}
```

Quoting is especially important for Kubernetes fields that expect strings.

Example values:

```yaml
application:
  version: "2026"
```

Rendered output:

```yaml
metadata:
  annotations:
    application-version: "2026"
```

Avoid blindly quoting numeric Kubernetes fields such as `spec.replicas` or container ports.

# 🗁 Using toYaml and nindent

The `toYaml` function converts structured values into YAML.

The `nindent` function adds a newline and indentation.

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
spec:
  containers:
    - name: application
      image: nginx

      resources:
        {{- toYaml .Values.resources | nindent 8 }}
```

Rendered output:

```yaml
spec:
  containers:
    - name: application
      image: nginx

      resources:
        requests:
          cpu: 200m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
```

This technique is useful for rendering nested Kubernetes configuration without manually reproducing every field.

# 🗁 Lists and Arrays in Values

Values can contain arrays.

Example:

```yaml
extraPorts:
  - name: http
    containerPort: 80
    protocol: TCP

  - name: https
    containerPort: 443
    protocol: TCP
```

Render the list using `range`:

```gotemplate
ports:
{{- range .Values.extraPorts }}
  - name: {{ .name }}
    containerPort: {{ .containerPort }}
    protocol: {{ .protocol }}
{{- end }}
```

Lists are useful for:

* Container ports.
* Environment variables.
* Volume mounts.
* Additional containers.
* Ingress hosts.
* Application arguments.

# 🗁 Environment-Specific Values

A common Helm practice is to maintain separate values files for each deployment environment.

Example directory:

```text
my-chart/
├── Chart.yaml
├── values.yaml
├── values/
│   ├── development.yaml
│   ├── staging.yaml
│   └── production.yaml
└── templates/
    ├── deployment.yaml
    └── service.yaml
```

Development configuration:

```yaml
replicaCount: 1

image:
  tag: development

resources:
  requests:
    cpu: 100m
    memory: 128Mi
```

Staging configuration:

```yaml
replicaCount: 2

image:
  tag: staging

resources:
  requests:
    cpu: 250m
    memory: 256Mi
```

Production configuration:

```yaml
replicaCount: 5

image:
  tag: "2.0.0"

resources:
  requests:
    cpu: 500m
    memory: 512Mi
```

Deploy to development:

```bash
helm upgrade --install web-app ./my-chart \
  --namespace development \
  --create-namespace \
  --values values/development.yaml
```

Deploy to staging:

```bash
helm upgrade --install web-app ./my-chart \
  --namespace staging \
  --create-namespace \
  --values values/staging.yaml
```

Deploy to production:

```bash
helm upgrade --install web-app ./my-chart \
  --namespace production \
  --create-namespace \
  --values values/production.yaml
```

This keeps the chart reusable while allowing each environment to have different settings.

# 🗁 Values Schema Validation

Helm supports JSON Schema validation through `values.schema.json`.

A schema can enforce:

* Required properties.
* Data types.
* Minimum and maximum values.
* Allowed values.
* String patterns.
* Nested object structures.

Example:

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "replicaCount": {
      "type": "integer",
      "minimum": 1,
      "maximum": 20
    },
    "image": {
      "type": "object",
      "properties": {
        "repository": {
          "type": "string",
          "minLength": 1
        },
        "tag": {
          "type": "string",
          "minLength": 1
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

Helm validates supplied values against this schema during chart operations that process the chart.

This helps detect invalid configuration before Kubernetes resources are deployed.

# 🗁 Values for Dependencies

Parent charts can configure their dependencies through nested values.

Suppose a parent chart includes a dependency named `redis`.

The parent chart can configure it like this:

```yaml
redis:
  architecture: standalone

  auth:
    enabled: true

  master:
    persistence:
      enabled: true
```

These values are passed to the dependency chart.

Dependency configuration makes it possible to manage an application stack through one parent chart.

Some dependencies also support global values shared across child charts.

Example:

```yaml
global:
  imageRegistry: registry.example.com
```

A dependency must explicitly support and reference global values for those settings to have an effect.

# 🗁 Disabling Dependencies

A dependency can expose an `enabled` value.

Example parent chart configuration:

```yaml
redis:
  enabled: true

postgresql:
  enabled: false
```

The parent chart can use dependency conditions in `Chart.yaml`:

```yaml
apiVersion: v2

name: application-stack

version: 1.0.0

dependencies:
  - name: redis
    version: "20.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: redis.enabled

  - name: postgresql
    version: "16.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
```

This allows users to enable or disable optional application components through values.

# 🗁 Sensitive Values and Secrets

Values files are not automatically encrypted or protected.

Sensitive information should not be stored in ordinary values files committed to source control.

Avoid configurations such as:

```yaml
database:
  username: admin
  password: super-secret-password
```

Better approaches include:

* Referencing existing Kubernetes Secrets.
* Using external secrets-management systems.
* Integrating a secure secret delivery mechanism.
* Restricting access to Helm release information.
* Avoiding sensitive values in CI/CD logs.

For example, a chart can reference an existing Secret:

```yaml
database:
  existingSecret: database-credentials

  usernameKey: username
  passwordKey: password
```

Template:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: {{ .Values.database.existingSecret }}
        key: {{ .Values.database.passwordKey }}
```

The chart references the Secret without embedding the password in its values.

# 🗁 Common Values Troubleshooting

**1. Incorrect value path**

A template references:

```gotemplate
{{ .Values.image.tag }}
```

But the supplied configuration uses:

```yaml
containerImage:
  tag: "2.0.0"
```

The paths do not match.

**2. Incorrect data type**

A template expects a number, but a string is supplied.

Use the correct type or a suitable schema validation rule.

**3. Values file precedence**

A later values file overrides an earlier file.

Check the order of `--values` arguments.

**4. Empty values**

An explicitly empty value can cause unexpected behavior when combined with `default` or `required`.

**5. Array replacement**

When overriding lists, Helm generally replaces the previous list rather than merging entries by their logical identity.

Supply the complete desired list when necessary.

**6. Invalid YAML**

Validate indentation, quoting, and data types in custom values files.

**7. Unexpected upgrade behavior**

Inspect previous release values and select the appropriate upgrade strategy.

Useful commands:

```bash
helm get values web-app \
  --namespace production \
  --all
```

```bash
helm template web-app ./my-chart \
  --values production.yaml \
  --debug
```

```bash
helm lint ./my-chart \
  --values production.yaml
```

# 🗁 Helm Values Best Practices

* Keep sensible defaults in `values.yaml`.
* Use descriptive and consistent configuration names.
* Group related settings into nested objects.
* Separate configuration from templates.
* Use environment-specific values files.
* Document important configuration options.
* Use `values.schema.json` for validation.
* Quote string values where appropriate.
* Preserve the intended types of numeric and Boolean values.
* Avoid unnecessary command-line overrides.
* Understand values precedence before upgrading releases.
* Use `--set-string` for string values that resemble numbers.
* Use `--set-file` for file-based configuration.
* Avoid storing plaintext secrets in values files.
* Use immutable image tags or digests.
* Review rendered manifests before production deployment.
* Keep values files under version control when they contain no secrets.

# 🗁 Key Takeaways

* Helm Values customize chart behavior without changing templates.
* `values.yaml` defines default configuration.
* `.Values` exposes configuration to templates.
* `--values` loads YAML configuration files.
* `--set` overrides individual values.
* `--set-string` forces string interpretation.
* `--set-file` loads values from files.
* `--set-json` supplies structured JSON values.
* Multiple values files are merged in command-line order.
* Later values files override earlier conflicting values.
* Command-line overrides have higher precedence than values files.
* `helm get values` inspects release configuration.
* `values.schema.json` validates configuration.
* Environment-specific values files support reusable deployments.
* Sensitive information should be managed through secure secret-delivery mechanisms.
