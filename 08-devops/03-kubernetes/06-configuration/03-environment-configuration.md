# Kubernetes Environment Configuration

Environment configuration is the process of supplying applications with environment-specific settings at runtime.

In Kubernetes, applications often need different configuration values depending on where they run, such as development, testing, staging, or production.

Kubernetes provides several mechanisms for managing these settings, including:

* Environment variables.
* ConfigMaps.
* Secrets.
* Pod specifications.
* Container arguments and commands.
* Volume-mounted configuration files.
* Downward API.
* Resource field references.

Proper environment configuration separates application code from deployment-specific settings and makes workloads easier to manage across multiple environments.

# 🗁 What Is Environment Configuration?

Environment configuration defines the values and settings an application needs to operate in a particular environment.

For example, an application may use different database endpoints:

| Environment | Database Host |
|---|---|
| Development | `dev-db.internal` |
| Testing | `test-db.internal` |
| Staging | `staging-db.internal` |
| Production | `prod-db.internal` |

The application code can remain unchanged while Kubernetes supplies the appropriate configuration.

Example environment variables:

```text
APP_ENV=production
APP_PORT=3000
LOG_LEVEL=info
DB_HOST=prod-db.internal
```

# 🗁 Why Environment Configuration Is Important

Environment configuration helps organizations deploy the same application consistently across different environments.

Important benefits include:

* Separating configuration from application code.
* Supporting multiple deployment environments.
* Avoiding environment-specific container images.
* Centralizing configuration management.
* Simplifying application updates.
* Improving deployment consistency.
* Supporting credential management.
* Making automated deployments easier.

A well-designed configuration strategy reduces accidental differences between staging and production environments.

# 🗁 Kubernetes Configuration Sources

Kubernetes supports several sources for application configuration.

| Source | Purpose |
|---|---|
| Direct environment variables | Simple fixed configuration |
| ConfigMaps | Non-confidential configuration |
| Secrets | Sensitive configuration |
| Container arguments | Runtime application options |
| Mounted volumes | File-based configuration |
| Downward API | Pod and container metadata |
| Resource field references | Runtime resource information |

These mechanisms can be combined depending on application requirements.

# 🗁 Direct Environment Variables

Environment variables can be defined directly in a container specification.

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
          value: production

        - name: APP_PORT
          value: "3000"

        - name: LOG_LEVEL
          value: info
```

The container receives the specified values when it starts.

Inspect environment variables:

```bash
kubectl exec application-pod -- env
```

Direct values are useful for small, stable configurations.

For larger configuration sets, ConfigMaps and Secrets provide better separation and reuse.

# 🗁 Environment Variables from ConfigMaps

ConfigMaps provide non-confidential configuration to containers.

Create a ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config

data:
  APP_ENV: production
  APP_PORT: "3000"
  LOG_LEVEL: info
  DB_HOST: database.internal
```

Reference individual values:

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

        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: application-config
              key: DB_HOST
```

Apply the resources:

```bash
kubectl apply -f application-config.yaml
kubectl apply -f application-pod.yaml
```

# 🗁 Importing Multiple ConfigMap Values

The `envFrom` field imports multiple configuration entries at once.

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

All eligible ConfigMap keys become environment variables.

A prefix can be added:

```yaml
envFrom:
  - prefix: APP_
    configMapRef:
      name: application-config
```

This is useful when multiple configuration sources contain overlapping variable names.

# 🗁 Environment Variables from Secrets

Secrets provide sensitive configuration values.

Create a Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: application-secret

type: Opaque

stringData:
  DB_USERNAME: appuser
  DB_PASSWORD: example-password
  API_TOKEN: example-token
```

Reference individual values:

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
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: application-secret
              key: DB_USERNAME

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: application-secret
              key: DB_PASSWORD
```

The container receives the sensitive values through its environment.

Importing all Secret entries is also possible:

```yaml
envFrom:
  - secretRef:
      name: application-secret
```

Use individual references when the application needs only specific credentials.

# 🗁 Combining ConfigMaps and Secrets

Applications commonly require both ordinary configuration and confidential credentials.

For example:

* ConfigMap: application environment, port, logging level, and database host.
* Secret: database username, database password, and API token.

A container can consume both resources.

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

        - secretRef:
            name: application-secret
```

This approach keeps ordinary settings separate from confidential values.

If both resources define the same environment-variable name, avoid relying on implicit precedence. Define the intended value explicitly in the container specification.

# 🗁 Environment-Specific Configuration

Different environments often require different values.

A common structure is:

```text
environments/
├── development/
│   ├── configmap.yaml
│   └── deployment.yaml
├── staging/
│   ├── configmap.yaml
│   └── deployment.yaml
└── production/
    ├── configmap.yaml
    └── deployment.yaml
```

Development ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config

data:
  APP_ENV: development
  LOG_LEVEL: debug
  DB_HOST: dev-db.internal
```

Production ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: application-config

data:
  APP_ENV: production
  LOG_LEVEL: info
  DB_HOST: prod-db.internal
```

Both environments can use the same Deployment structure while providing different configuration values.

Apply development configuration:

```bash
kubectl apply -f environments/development/
```

Apply production configuration:

```bash
kubectl apply -f environments/production/
```

The target cluster and namespace should be selected deliberately before applying environment-specific manifests.

# 🗁 Using Namespaces for Environment Separation

Namespaces can separate workloads and configuration within a Kubernetes cluster.

Create namespaces:

```bash
kubectl create namespace development
kubectl create namespace staging
kubectl create namespace production
```

Create environment-specific ConfigMaps:

```bash
kubectl create configmap application-config \
  --from-literal=APP_ENV=development \
  -n development
```

```bash
kubectl create configmap application-config \
  --from-literal=APP_ENV=staging \
  -n staging
```

```bash
kubectl create configmap application-config \
  --from-literal=APP_ENV=production \
  -n production
```

Inspect them:

```bash
kubectl get configmaps -A
```

Each namespace can contain a resource with the same name without conflict.

Namespaces provide logical separation, but production isolation may also require separate clusters, network policies, RBAC, resource quotas, and admission controls.

# 🗁 Using Environment Variables with Deployments

Deployments define environment configuration inside their Pod templates.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-application

spec:
  replicas: 2

  selector:
    matchLabels:
      app: web-application

  template:
    metadata:
      labels:
        app: web-application

    spec:
      containers:
        - name: web
          image: nginx:alpine

          env:
            - name: APP_ENV
              value: production

            - name: APP_PORT
              value: "3000"

          envFrom:
            - configMapRef:
                name: application-config

            - secretRef:
                name: application-secret
```

When the Deployment creates Pods, Kubernetes supplies the configured values to their containers.

Inspect the Deployment:

```bash
kubectl get deployment web-application
```

Inspect its Pod template:

```bash
kubectl get deployment web-application -o yaml
```

# 🗁 Container Commands and Arguments

Kubernetes allows commands and arguments to be configured for containers.

The `command` field overrides the container image's default entrypoint.

The `args` field supplies arguments to the command.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-pod

spec:
  containers:
    - name: application
      image: busybox:1.36

      command:
        - sh
        - -c

      args:
        - echo "Environment: $APP_ENV"; sleep 3600

      env:
        - name: APP_ENV
          value: production
```

The command executes inside the container.

Configuration values can also be referenced in commands and arguments using Kubernetes environment-variable expansion.

Example:

```yaml
command:
  - sh
  - -c

args:
  - echo "$(APP_ENV)"
```

The `$(VARIABLE_NAME)` syntax performs Kubernetes environment-variable expansion in supported command and argument fields.

It is distinct from shell expansion such as `$VARIABLE_NAME`.

# 🗁 Using the Downward API

The Downward API allows containers to access information about their own Pod and container.

It can expose:

* Pod name.
* Pod namespace.
* Pod IP address.
* Node name.
* Service account name.
* Pod labels.
* Pod annotations.
* Container resource requests and limits.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-pod
  labels:
    app: web

spec:
  containers:
    - name: application
      image: nginx:alpine

      env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name

        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace

        - name: POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP

        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
```

The application can access these values through environment variables.

The Downward API avoids hardcoding Pod-specific metadata into application configuration.

# 🗁 Downward API Volume

The Downward API can also expose metadata through a volume.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-pod
  labels:
    app: web
    environment: production

spec:
  containers:
    - name: application
      image: nginx:alpine

      volumeMounts:
        - name: pod-information
          mountPath: /etc/pod-info
          readOnly: true

  volumes:
    - name: pod-information
      downwardAPI:
        items:
          - path: pod-name
            fieldRef:
              fieldPath: metadata.name

          - path: namespace
            fieldRef:
              fieldPath: metadata.namespace

          - path: labels
            fieldRef:
              fieldPath: metadata.labels
```

The mounted directory contains files representing the selected metadata.

This is useful for applications that expect configuration or metadata in file form.

# 🗁 Resource Field References

The Downward API can expose container resource requests and limits.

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

      resources:
        requests:
          cpu: "250m"
          memory: "128Mi"

        limits:
          cpu: "500m"
          memory: "256Mi"

      env:
        - name: CPU_REQUEST
          valueFrom:
            resourceFieldRef:
              containerName: application
              resource: requests.cpu

        - name: MEMORY_LIMIT
          valueFrom:
            resourceFieldRef:
              containerName: application
              resource: limits.memory
```

Applications can use these values to understand their configured resource allocation.

The exact representation depends on the resource and its divisor configuration.

# 🗁 Environment Configuration Through Mounted Files

Some applications require configuration files instead of environment variables.

ConfigMaps and Secrets can be mounted into containers.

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

The application can read configuration files from `/etc/application`.

This approach is particularly useful for:

* NGINX configuration.
* Database configuration files.
* Application YAML files.
* Logging configuration.
* Service-specific settings.

# 🗁 Environment Variable Expansion

Kubernetes supports environment-variable references in selected Pod specification fields.

For example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application-pod

spec:
  containers:
    - name: application
      image: busybox:1.36

      env:
        - name: APP_ENV
          value: production

        - name: APP_MESSAGE
          value: "Running in $(APP_ENV)"
```

The resulting environment variable is:

```text
APP_MESSAGE=Running in production
```

Variable references are resolved using the environment variables defined for the container.

An unresolved reference may remain in its literal form.

# 🗁 Configuration Updates and Pod Restarts

Configuration updates do not behave identically for every consumption method.

| Configuration Method | Existing Container Automatically Updated? |
|---|---|
| Direct environment variables | No |
| ConfigMap environment variables | No |
| Secret environment variables | No |
| Normal ConfigMap volume | Eventually |
| Normal Secret volume | Eventually |
| ConfigMap or Secret through `subPath` | No |
| Application-level configuration reload | Depends on implementation |

Environment-variable changes require container recreation.

A Deployment can be restarted with:

```bash
kubectl rollout restart deployment web-application
```

Check rollout progress:

```bash
kubectl rollout status deployment web-application
```

For mounted files, the application must be able to detect and reload updated configuration.

# 🗁 Configuration Versioning

Versioned configuration resources help make deployments predictable.

Example:

```text
application-config-v1
application-config-v2
application-config-v3
```

A Deployment references a specific configuration version.

```yaml
envFrom:
  - configMapRef:
      name: application-config-v2
```

When configuration changes, create a new resource and update the Pod template.

Benefits include:

* Clear configuration history.
* Predictable Pod replacement.
* Easier rollback.
* Better deployment traceability.
* Reduced ambiguity during troubleshooting.

The same approach can be applied to versioned Secrets.

# 🗁 Kustomize for Environment Configuration

Kustomize helps manage environment-specific Kubernetes manifests.

It allows a common base configuration to be reused with environment-specific overlays.

Example structure:

```text
kubernetes/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── development/
    │   └── kustomization.yaml
    ├── staging/
    │   └── kustomization.yaml
    └── production/
        └── kustomization.yaml
```

Base `kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

configMapGenerator:
  - name: application-config
    literals:
      - APP_ENV=development
      - LOG_LEVEL=debug
```

Production overlay:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

configMapGenerator:
  - name: application-config
    behavior: replace
    literals:
      - APP_ENV=production
      - LOG_LEVEL=info
```

Build the production manifests:

```bash
kubectl kustomize overlays/production
```

Apply them:

```bash
kubectl apply -k overlays/production
```

Kustomize can generate hashed configuration resource names, allowing changes to generated ConfigMaps to update references in supported workloads and trigger new rollouts.

# 🗁 Helm for Environment Configuration

Helm provides templating and values files for managing application configuration.

Example structure:

```text
application-chart/
├── Chart.yaml
├── values.yaml
├── values-development.yaml
├── values-staging.yaml
├── values-production.yaml
└── templates/
    ├── deployment.yaml
    └── configmap.yaml
```

Default `values.yaml`:

```yaml
replicaCount: 2

application:
  environment: development
  logLevel: debug

service:
  port: 80
```

Production values:

```yaml
replicaCount: 4

application:
  environment: production
  logLevel: info

service:
  port: 80
```

Install or upgrade with production values:

```bash
helm upgrade --install application ./application-chart \
  --namespace production \
  --create-namespace \
  -f values-production.yaml
```

Helm helps maintain reusable deployment templates while allowing environment-specific values.

Sensitive credentials should be managed through an appropriate Secret or external secret-management integration rather than committed as ordinary Helm values.

# 🗁 Configuration Validation

Configuration errors can cause application startup failures or unexpected behavior.

Validation should occur before deployment whenever possible.

Common validation techniques include:

* YAML syntax validation.
* Kubernetes schema validation.
* Required environment-variable checks.
* Application configuration validation.
* Secret and ConfigMap reference checks.
* Deployment manifest review.
* Staging environment testing.

Validate Kubernetes manifests:

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

Validate against the API server:

```bash
kubectl apply --dry-run=server -f deployment.yaml
```

Render Kustomize manifests:

```bash
kubectl kustomize overlays/production
```

Render Helm templates:

```bash
helm template application ./application-chart \
  -f values-production.yaml
```

Application-level validation should also verify that required configuration values exist and have valid formats.

# 🗁 Production Environment Configuration Example

A production application commonly uses:

* ConfigMap for non-confidential settings.
* Secret for credentials.
* Deployment for application lifecycle.
* Resource requests and limits.
* Namespace for environment organization.

ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
  namespace: production

data:
  APP_ENV: production
  LOG_LEVEL: info
  DB_HOST: postgres.production.svc.cluster.local
  DB_PORT: "5432"
```

Secret:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: web-secret
  namespace: production

type: Opaque

stringData:
  DB_USERNAME: webapp
  DB_PASSWORD: example-password
```

Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-application
  namespace: production

spec:
  replicas: 3

  selector:
    matchLabels:
      app: web-application

  template:
    metadata:
      labels:
        app: web-application

    spec:
      containers:
        - name: web
          image: example/web-application:1.0.0

          ports:
            - containerPort: 3000

          envFrom:
            - configMapRef:
                name: web-config

          env:
            - name: DB_USERNAME
              valueFrom:
                secretKeyRef:
                  name: web-secret
                  key: DB_USERNAME

            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: web-secret
                  key: DB_PASSWORD

          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"

            limits:
              cpu: "1"
              memory: "512Mi"
```

Apply the resources:

```bash
kubectl apply -f web-config.yaml
kubectl apply -f web-secret.yaml
kubectl apply -f web-deployment.yaml
```

Verify:

```bash
kubectl get configmaps -n production
kubectl get secrets -n production
kubectl get deployments -n production
kubectl get pods -n production
```

This structure provides a clear separation between application configuration, confidential credentials, and workload definitions.

# 🗁 Environment Configuration Troubleshooting

**1. Verify the Pod**

```bash
kubectl get pods -n production
```

**2. Inspect Pod events**

```bash
kubectl describe pod POD_NAME -n production
```

**3. Check ConfigMaps**

```bash
kubectl get configmaps -n production
```

**4. Check Secrets**

```bash
kubectl get secrets -n production
```

**5. Inspect container environment**

```bash
kubectl exec POD_NAME -n production -- env
```

**6. Inspect mounted configuration files**

```bash
kubectl exec POD_NAME -n production -- ls -la /etc/application
```

**7. Check Deployment configuration**

```bash
kubectl get deployment web-application \
  -n production -o yaml
```

**8. Verify namespace consistency**

Ensure that the Pod, ConfigMap, and Secret references belong to the same namespace.

**9. Check application logs**

```bash
kubectl logs POD_NAME -n production
```

**10. Inspect recent events**

```bash
kubectl get events -n production \
  --sort-by=.metadata.creationTimestamp
```

# 🗁 Common Environment Configuration Problems

| Problem | Possible Cause |
|---|---|
| Application cannot connect to database | Incorrect database host or credentials |
| Environment variable missing | Incorrect reference or key name |
| Container fails to start | Required Secret or ConfigMap missing |
| Old configuration still active | Existing container has not been recreated |
| Mounted configuration not updated | `subPath` mount or projection delay |
| Application ignores configuration | Incorrect variable name or application parsing |
| Wrong environment selected | Incorrect namespace or values file |
| Deployment fails validation | Invalid YAML or unsupported field |
| Sensitive value exposed | Credentials placed in ordinary configuration |
| Different behavior across environments | Configuration drift |

# 🗁 Environment Configuration Best Practices

* Separate configuration from application code.
* Use ConfigMaps for non-confidential configuration.
* Use Secrets or external secret-management systems for credentials.
* Maintain separate configuration for development, staging, and production.
* Use namespaces or separate clusters according to isolation requirements.
* Keep environment-variable names consistent across environments.
* Validate configuration before deployment.
* Avoid hardcoding environment-specific values into container images.
* Use Kustomize or Helm for reusable environment-specific manifests.
* Version configuration when predictable rollouts and rollback are required.
* Restart workloads when environment-variable updates must take effect.
* Configure resource requests and limits deliberately.
* Avoid exposing credentials through logs or command output.
* Document required configuration values and their expected formats.
* Test production-like configuration in staging before release.

# 🗁 Key Takeaways

* Environment configuration supplies runtime settings to Kubernetes applications.
* Kubernetes supports environment variables, ConfigMaps, Secrets, mounted files, and the Downward API.
* ConfigMaps manage non-confidential configuration.
* Secrets manage sensitive configuration.
* Namespaces can organize environment-specific workloads and configuration.
* Environment variables are fixed for the lifetime of an existing container.
* Mounted configuration files can receive updates, subject to projection behavior and application reload support.
* Kustomize and Helm help manage reusable environment-specific manifests.
* Configuration validation reduces deployment errors.
* A consistent configuration strategy improves application portability, security, and operational reliability.
