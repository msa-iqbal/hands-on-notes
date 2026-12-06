# Kubernetes ConfigMaps

A ConfigMap is a Kubernetes API object used to store non-confidential configuration data as key-value pairs.

It allows applications to consume configuration without embedding environment-specific settings directly into container images.

ConfigMaps help separate application configuration from application code and container images.

For example, an application might need different database hostnames, API endpoints, feature flags, or logging settings in development, testing, and production environments.

Instead of rebuilding the container image for each environment, Kubernetes can provide the appropriate configuration through a ConfigMap.

# 🗁 What Is a ConfigMap?

A ConfigMap stores configuration data that can be consumed by Pods.

It supports:

* Key-value configuration.
* Configuration files.
* Environment variables.
* Command-line arguments.
* Mounted configuration volumes.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config

data:
  APP_NAME: Hands-on-Notes
  APP_ENV: production
  APP_PORT: "3000"
  LOG_LEVEL: info
```

The ConfigMap contains four configuration entries.

A Pod can reference these values without including them directly in its container image.

# 🗁 Why ConfigMaps Are Needed

Applications commonly require configuration that changes between environments.

Examples include:

* Database hostnames.
* Application ports.
* Logging levels.
* API base URLs.
* Feature flags.
* Cache configuration.
* Application configuration files.

ConfigMaps provide several benefits:

* Separate configuration from application code.
* Reuse container images across environments.
* Centralize configuration management.
* Simplify application deployment.
* Support configuration injection through environment variables and mounted files.
* Reduce configuration duplication across workloads.

# 🗁 ConfigMap Architecture

A ConfigMap is stored in the Kubernetes API and referenced by a Pod.

```mermaid
flowchart TD
    A["Administrator"] --> B["Create ConfigMap"]
    B --> C["Kubernetes API"]
    C --> D["Pod Specification"]
    D --> E["Container"]
    E --> F["Environment Variables"]
    E --> G["Mounted Configuration Files"]
    F --> H["Application"]
    G --> H
```

The application receives configuration through the selected integration method.

# 🗁 Creating a ConfigMap with YAML

Create a file named `application-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config

data:
  APP_NAME: Hands-on-Notes
  APP_ENV: production
  APP_PORT: "3000"
  LOG_LEVEL: info
```

Apply the configuration:

```bash
kubectl apply -f application-config.yaml
```

Verify the resource:

```bash
kubectl get configmaps
```

Inspect its contents:

```bash
kubectl describe configmap application-config
```

Display the complete YAML:

```bash
kubectl get configmap application-config -o yaml
```

# 🗁 Creating a ConfigMap with kubectl

A ConfigMap can also be created directly from the command line.

Create one from literal values:

```bash
kubectl create configmap application-config \
  --from-literal=APP_NAME=Hands-on-Notes \
  --from-literal=APP_ENV=production \
  --from-literal=APP_PORT=3000 \
  --from-literal=LOG_LEVEL=info
```

Inspect it:

```bash
kubectl get configmap application-config -o yaml
```

This approach is convenient for small configuration sets and scripts.

# 🗁 ConfigMap from an Environment File

Kubernetes can create a ConfigMap from a file containing environment-style key-value pairs.

Create `application.env`:

```env
APP_NAME=Hands-on-Notes
APP_ENV=production
APP_PORT=3000
LOG_LEVEL=info
```

Create the ConfigMap:

```bash
kubectl create configmap application-config \
  --from-env-file=application.env
```

The resulting ConfigMap contains the entries from the file.

Inspect it:

```bash
kubectl describe configmap application-config
```

This is useful when configuration is already maintained in environment files.

# 🗁 ConfigMap from a File

A ConfigMap can store the contents of an individual configuration file.

Create `app.conf`:

```ini
server:
  port: 3000

application:
  name: Hands-on-Notes
  environment: production

logging:
  level: info
```

Create the ConfigMap:

```bash
kubectl create configmap application-config \
  --from-file=app.conf
```

The file becomes a ConfigMap entry named `app.conf`.

Inspect it:

```bash
kubectl get configmap application-config -o yaml
```

The file contents are stored as a string in the ConfigMap's `data` field.

# 🗁 ConfigMap from a Directory

A directory containing multiple configuration files can also be used.

Example directory:

```text
config/
├── app.conf
├── database.conf
└── logging.conf
```

Create the ConfigMap:

```bash
kubectl create configmap application-config \
  --from-file=./config/
```

Kubernetes creates an entry for each eligible file.

The filenames become the corresponding ConfigMap keys.

# 🗁 ConfigMap Data Fields

A ConfigMap supports two primary data fields.

**data**

Stores UTF-8 string values.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config

data:
  APP_ENV: production
  APP_PORT: "3000"
```

**binaryData**

Stores binary data encoded using Base64.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config

binaryData:
  application.bin: SGVsbG8=
```

`data` is intended for text configuration, while `binaryData` supports binary content.

A ConfigMap is limited to approximately 1 MiB of data. Larger configuration datasets should use an appropriate external configuration or storage mechanism.

# 🗁 Using ConfigMap as Environment Variables

A Pod can import individual ConfigMap values into a container's environment.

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

      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: application-config
              key: APP_ENV
```

The container receives the value as the `APP_ENV` environment variable.

Multiple entries can be configured using additional `env` items.

# 🗁 Importing All ConfigMap Values

The `envFrom` field imports all eligible ConfigMap entries as environment variables.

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

      envFrom:
        - configMapRef:
            name: application-config
```

If the ConfigMap contains:

```yaml
data:
  APP_NAME: Hands-on-Notes
  APP_ENV: production
  APP_PORT: "3000"
```

The container receives:

```text
APP_NAME=Hands-on-Notes
APP_ENV=production
APP_PORT=3000
```

An optional prefix can be added:

```yaml
envFrom:
  - prefix: APP_
    configMapRef:
      name: application-config
```

This is useful when multiple configuration sources contain overlapping keys.

# 🗁 Using ConfigMap as Volume

ConfigMaps can be mounted into containers as volumes.

Each ConfigMap key becomes a file in the mounted directory.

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
        - name: application-config
          mountPath: /etc/application
          readOnly: true

  volumes:
    - name: application-config
      configMap:
        name: application-config
```

If the ConfigMap contains:

```yaml
data:
  APP_ENV: production
  APP_PORT: "3000"
```

The mounted directory contains:

```text
/etc/application/
├── APP_ENV
└── APP_PORT
```

The application can read the values from these files.

# 🗁 Mounting a Specific ConfigMap Key

Sometimes an application needs only one configuration file.

The `items` field selects specific keys and maps them to file paths.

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
        - name: nginx-config
          mountPath: /etc/nginx/conf.d
          readOnly: true

  volumes:
    - name: nginx-config
      configMap:
        name: nginx-config

        items:
          - key: default.conf
            path: default.conf
```

Only the selected key is projected into the volume.

# 🗁 Using ConfigMap with a Deployment

ConfigMaps are commonly referenced by Deployments.

Example ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config

data:
  APP_ENV: production
  APP_PORT: "3000"
```

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: web-app

  template:
    metadata:
      labels:
        app: web-app

    spec:
      containers:
        - name: web
          image: nginx:alpine

          envFrom:
            - configMapRef:
                name: web-config

          ports:
            - containerPort: 80
```

Apply both resources:

```bash
kubectl apply -f web-config.yaml
kubectl apply -f web-deployment.yaml
```

Verify:

```bash
kubectl get configmap
kubectl get deployments
kubectl get pods
```

The Deployment creates Pods that receive the configuration from the ConfigMap.

# 🗁 ConfigMap Updates

ConfigMaps can be updated after creation.

Update the YAML:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config

data:
  APP_ENV: production
  APP_PORT: "8080"
  LOG_LEVEL: debug
```

Apply the updated configuration:

```bash
kubectl apply -f web-config.yaml
```

Or update an individual entry:

```bash
kubectl patch configmap web-config \
  -p '{"data":{"APP_PORT":"8080"}}'
```

The effect of an update depends on how the application consumes the ConfigMap.

| Consumption Method | Update Behavior |
|---|---|
| Environment variables | Existing container environment does not change |
| Normal ConfigMap volume | Updated files are eventually projected |
| `subPath` volume mount | Automatic updates are not propagated |
| Application-level reload | Depends on application implementation |

Mounted ConfigMap updates are not instantaneous. Applications must also be capable of reloading the changed configuration.

For environment-variable changes, recreate or restart the Pods to apply the new values.

# 🗁 Restarting Pods After ConfigMap Updates

A Deployment can be restarted using:

```bash
kubectl rollout restart deployment web-app
```

Check rollout status:

```bash
kubectl rollout status deployment web-app
```

Inspect the Pods:

```bash
kubectl get pods
```

A common alternative is to use a checksum annotation in the Pod template so configuration changes trigger a new Deployment rollout.

This pattern is often implemented through Helm or Kustomize.

# 🗁 Optional and Required ConfigMap References

A ConfigMap reference can be marked optional.

Example:

```yaml
envFrom:
  - configMapRef:
      name: optional-config
      optional: true
```

When the ConfigMap does not exist, the container can still start without the referenced configuration.

For a required configuration, omit `optional` or set it to `false`.

Example:

```yaml
envFrom:
  - configMapRef:
      name: required-config
      optional: false
```

A missing required ConfigMap can prevent the container from starting.

The `optional` field is useful when applications support optional configuration values.

# 🗁 ConfigMap in Different Namespaces

ConfigMaps are namespaced resources.

A Pod can reference only a ConfigMap in its own namespace.

For example:

```yaml
metadata:
  name: application-config
  namespace: production
```

A Pod in the `production` namespace can reference this ConfigMap.

A Pod in the `development` namespace cannot directly reference it.

Inspect ConfigMaps across namespaces:

```bash
kubectl get configmaps -A
```

Create a ConfigMap in a specific namespace:

```bash
kubectl create configmap application-config \
  --from-literal=APP_ENV=production \
  -n production
```

Namespace separation helps organize configuration for different applications and environments.

# 🗁 Immutable ConfigMaps

Kubernetes supports immutable ConfigMaps.

An immutable ConfigMap cannot have its data changed after creation.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config-v1

immutable: true

data:
  APP_ENV: production
  APP_PORT: "3000"
```

Apply it:

```bash
kubectl apply -f application-config.yaml
```

Benefits include:

* Preventing accidental configuration changes.
* Reducing unnecessary update watches.
* Supporting versioned configuration workflows.
* Making configuration changes more explicit.

To change an immutable ConfigMap, create a new ConfigMap with a different name and update the Pod template to reference it.

Immutable ConfigMaps cannot be made mutable again. They must be deleted and recreated if a different configuration is required.

# 🗁 ConfigMap Versioning

Versioned ConfigMaps provide a controlled way to deploy configuration changes.

For example:

```text
application-config-v1
application-config-v2
application-config-v3
```

A Deployment can reference a specific version:

```yaml
envFrom:
  - configMapRef:
      name: application-config-v2
```

This approach provides:

* Explicit configuration versions.
* Predictable rollouts.
* Easier rollback.
* Better deployment traceability.

Old versions can be retained until no running workloads depend on them.

# 🗁 ConfigMap with Application Configuration Files

A common production pattern is to store an application's configuration file in a ConfigMap and mount it into the container.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config

data:
  default.conf: |
    server {
        listen 80;
        server_name example.com;

        location / {
            root /usr/share/nginx/html;
            index index.html;
        }
    }
```

Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:alpine

          ports:
            - containerPort: 80

          volumeMounts:
            - name: nginx-config
              mountPath: /etc/nginx/conf.d
              readOnly: true

      volumes:
        - name: nginx-config
          configMap:
            name: nginx-config
```

The application receives the configuration file through the mounted volume.

Whether NGINX applies a changed configuration automatically depends on its reload behavior. A reload or Pod restart may be necessary.

# 🗁 ConfigMap and Secret Differences

ConfigMaps and Secrets both provide configuration to Pods, but they serve different purposes.

| Feature | ConfigMap | Secret |
|---|---|---|
| Intended data | Non-confidential configuration | Confidential data |
| Common contents | URLs, flags, ports | Passwords, tokens, certificates |
| Environment variables | Supported | Supported |
| Volume mounts | Supported | Supported |
| Base64 representation | Used for binaryData | Used for data representation |
| Confidentiality controls | Standard Kubernetes API controls | Additional Secret-specific handling and controls |

Do not store passwords, API tokens, private keys, or other confidential information in ConfigMaps.

Base64 encoding does not provide encryption.

# 🗁 ConfigMap Troubleshooting

**1. Verify that the ConfigMap exists**

```bash
kubectl get configmaps
```

**2. Inspect its contents**

```bash
kubectl describe configmap application-config
```

**3. Check the namespace**

```bash
kubectl get configmap application-config -n production
```

Ensure that the Pod and ConfigMap are in the same namespace.

**4. Inspect the Pod**

```bash
kubectl describe pod application-pod
```

Review events for missing ConfigMaps or missing keys.

**5. Check container environment variables**

```bash
kubectl exec application-pod -- env
```

Verify that the expected values are present.

**6. Inspect mounted configuration files**

```bash
kubectl exec application-pod -- ls -la /etc/application
```

Read a specific file:

```bash
kubectl exec application-pod -- cat /etc/application/APP_ENV
```

**7. Check key names**

Ensure that the Pod references an existing ConfigMap key.

**8. Verify update behavior**

Check whether the application consumes environment variables, mounted files, or `subPath` mounts.

**9. Restart the Deployment if required**

```bash
kubectl rollout restart deployment application
```

**10. Inspect recent events**

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

# 🗁 Common ConfigMap Problems

| Problem | Possible Cause |
|---|---|
| ConfigMap not found | Incorrect name or namespace |
| Container fails to start | Missing required ConfigMap |
| Environment variable missing | Incorrect key or reference |
| Configuration file missing | Incorrect volume or item mapping |
| Updated value not visible | Environment variables are not updated in running containers |
| Mounted file not updated | `subPath` mount or projection delay |
| Application ignores updated file | Application does not reload configuration |
| ConfigMap creation fails | Invalid YAML or unsupported data |
| Configuration exceeds size limit | ConfigMap data exceeds approximately 1 MiB |

# 🗁 ConfigMap Best Practices

* Store only non-confidential configuration in ConfigMaps.
* Keep application code and environment-specific settings separate.
* Use meaningful and consistent ConfigMap names.
* Use namespaces to separate environment-specific configuration.
* Prefer declarative YAML for repeatable deployments.
* Use immutable ConfigMaps when configuration should not change in place.
* Version configuration when predictable rollouts and rollback are important.
* Use mounted files for applications that expect configuration files.
* Use environment variables for simple configuration values.
* Restart workloads when environment-variable changes must take effect.
* Avoid assuming that applications automatically reload changed configuration.
* Keep ConfigMaps small and focused.
* Use Secrets for confidential information.
* Include configuration validation in deployment pipelines.

# 🗁 Key Takeaways

* A ConfigMap stores non-confidential application configuration.
* ConfigMaps separate configuration from container images.
* Configuration can be consumed through environment variables, command-line arguments, or mounted volumes.
* ConfigMaps can be created from YAML, literal values, environment files, individual files, and directories.
* ConfigMaps are namespaced resources.
* Environment-variable updates do not automatically change existing containers.
* Mounted ConfigMap volumes can receive updates, but applications may need to reload their configuration.
* Immutable and versioned ConfigMaps support predictable deployment workflows.
* ConfigMaps should never be used to store confidential credentials.
* Effective ConfigMap management improves application portability and deployment consistency.
