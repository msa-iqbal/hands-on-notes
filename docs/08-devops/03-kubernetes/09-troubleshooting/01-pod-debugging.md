# Kubernetes Pod Debugging

Pod debugging is the process of identifying, diagnosing, and resolving problems that prevent Kubernetes Pods from being created, scheduled, started, or operating correctly.

Pods are the smallest deployable units in Kubernetes. Since applications run inside Pods, understanding Pod troubleshooting is essential for maintaining reliable Kubernetes workloads.

This document covers common Pod failures, diagnostic commands, event analysis, container logs, resource problems, and practical debugging workflows.

# 🗁 Understanding the Pod Lifecycle

A Pod moves through several lifecycle phases.

| Phase | Description |
|---|---|
| `Pending` | Pod has been accepted but containers are not ready to run |
| `Running` | At least one container is running or starting |
| `Succeeded` | All containers completed successfully |
| `Failed` | All containers terminated unsuccessfully |
| `Unknown` | Pod state cannot be determined |

A Pod can also have conditions such as:

* `PodScheduled`
* `PodReadyToStartContainers`
* `Initialized`
* `ContainersReady`
* `Ready`

The Pod phase alone does not explain every failure. Inspect its conditions, container states, and events to identify the actual problem.

# 🗁 Pod Debugging Workflow

A systematic troubleshooting workflow helps isolate problems.

```mermaid
flowchart TD
    A["Pod Problem Detected"] --> B["Get Pod Status"]
    B --> C["Describe Pod"]
    C --> D["Inspect Events"]
    D --> E["Check Container Logs"]
    E --> F["Inspect Container State"]
    F --> G["Check Resources and Configuration"]
    G --> H["Identify Root Cause"]
    H --> I["Apply Corrective Action"]
    I --> J["Verify Pod Health"]
```

Start with the least intrusive diagnostic commands before changing workloads.

# 🗁 Listing Pods

List Pods in the current namespace:

```bash
kubectl get pods
```

List Pods in all namespaces:

```bash
kubectl get pods --all-namespaces
```

List Pods in a specific namespace:

```bash
kubectl get pods -n production
```

Display additional information:

```bash
kubectl get pods -o wide
```

Continuously watch Pod status:

```bash
kubectl get pods -w
```

Filter Pods using labels:

```bash
kubectl get pods -l app=web
```

Display Pod status and node placement:

```bash
kubectl get pods -o wide \
  --namespace production
```

These commands provide an initial overview of workload health.

# 🗁 Inspecting Pod Details

The `kubectl describe pod` command displays detailed information about a Pod.

```bash
kubectl describe pod web-app
```

For a specific namespace:

```bash
kubectl describe pod web-app \
  --namespace production
```

Important sections include:

| Section | Information |
|---|---|
| Name | Pod name |
| Namespace | Pod namespace |
| Node | Assigned worker node |
| Status | Current Pod phase |
| Conditions | Scheduling and readiness conditions |
| Containers | Container configuration and state |
| Volumes | Mounted storage |
| Events | Recent Kubernetes events |

The Events section is especially useful because it often explains why a Pod cannot start.

# 🗁 Understanding Pod Events

Kubernetes generates events when important cluster operations occur.

Display recent events:

```bash
kubectl get events
```

Display events in a namespace:

```bash
kubectl get events \
  --namespace production
```

Sort events by creation time:

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

Display events related to a specific Pod:

```bash
kubectl get events \
  --field-selector involvedObject.name=web-app
```

Event reasons commonly encountered during troubleshooting:

| Event Reason | Possible Meaning |
|---|---|
| `Scheduled` | Pod assigned to a node |
| `FailedScheduling` | Scheduler cannot place the Pod |
| `Pulling` | Container image download started |
| `Pulled` | Container image downloaded |
| `Failed` | An operation failed |
| `BackOff` | Kubernetes is delaying another retry |
| `Unhealthy` | A health probe failed |
| `Killing` | Container is being terminated |
| `Evicted` | Pod removed due to node resource pressure |
| `FailedMount` | Volume mount operation failed |

Events are temporary diagnostic records and may be removed after the cluster's configured event retention period.

# 🗁 Viewing Container Logs

Container logs help identify application startup failures and runtime errors.

View logs:

```bash
kubectl logs web-app
```

Specify a namespace:

```bash
kubectl logs web-app \
  --namespace production
```

Follow logs continuously:

```bash
kubectl logs -f web-app
```

Display the last 100 lines:

```bash
kubectl logs web-app --tail=100
```

Display logs from the previous five minutes:

```bash
kubectl logs web-app --since=5m
```

Add timestamps:

```bash
kubectl logs web-app --timestamps
```

These options help narrow down the relevant application output.

# 🗁 Debugging Multiple Containers

A Pod can contain multiple containers.

List container names:

```bash
kubectl get pod web-app \
  -o jsonpath='{.spec.containers[*].name}'
```

Inspect logs from a specific container:

```bash
kubectl logs web-app \
  -c application
```

Inspect logs from a sidecar:

```bash
kubectl logs web-app \
  -c log-agent
```

Follow a particular container:

```bash
kubectl logs -f web-app \
  -c application
```

Without `-c`, Kubernetes uses the default container selection behavior, which may be ambiguous when multiple containers exist.

# 🗁 Previous Container Logs

When a container crashes and restarts, its previous logs can help identify the original failure.

Use:

```bash
kubectl logs web-app --previous
```

For a specific container:

```bash
kubectl logs web-app \
  -c application \
  --previous
```

This is particularly useful for investigating `CrashLoopBackOff`.

Previous logs are generally available for the immediately preceding container instance while the node still retains them.

# 🗁 Understanding CrashLoopBackOff

`CrashLoopBackOff` indicates that a container repeatedly terminates and Kubernetes is delaying subsequent restart attempts.

It is a container restart condition, not a Pod phase.

Common causes include:

* Application startup errors.
* Invalid environment variables.
* Missing configuration files.
* Incorrect command or arguments.
* Missing dependencies.
* Database connection failures.
* Permission problems.
* Failed startup or liveness probes.
* Memory limit violations.

Check Pod status:

```bash
kubectl get pods
```

Inspect the Pod:

```bash
kubectl describe pod web-app
```

Check previous logs:

```bash
kubectl logs web-app --previous
```

Inspect container termination information:

```bash
kubectl get pod web-app \
  -o jsonpath='{.status.containerStatuses[*].lastState.terminated}'
```

Correct the underlying application or configuration problem rather than repeatedly deleting the Pod.

# 🗁 Debugging ImagePullBackOff

`ImagePullBackOff` indicates that Kubernetes cannot retrieve a required container image and is delaying another pull attempt.

Common causes:

* Incorrect image repository.
* Nonexistent image tag.
* Private registry authentication failure.
* Registry connectivity problems.
* Image pull rate limits.
* DNS resolution problems.
* Registry certificate or TLS problems.

Inspect the Pod:

```bash
kubectl describe pod web-app
```

Inspect the image configuration:

```bash
kubectl get pod web-app \
  -o jsonpath='{.spec.containers[*].image}'
```

Verify the image:

```bash
docker pull nginx:1.28
```

Check image pull secrets:

```bash
kubectl get pod web-app \
  -o jsonpath='{.spec.imagePullSecrets[*].name}'
```

Inspect the Secret:

```bash
kubectl get secret registry-credentials \
  --namespace production
```

Verify that:

* The image repository exists.
* The tag is correct.
* Registry credentials are valid.
* The image pull Secret exists in the Pod's namespace.
* The node can reach the registry.

# 🗁 Debugging ErrImagePull

`ErrImagePull` indicates that an image pull attempt failed.

Unlike `ImagePullBackOff`, which describes the retry-backoff condition, `ErrImagePull` represents the failed pull operation.

Inspect detailed events:

```bash
kubectl describe pod web-app
```

Look for messages such as:

```text
Failed to pull image
unauthorized: authentication required
manifest unknown
repository does not exist
```

The error message usually identifies whether the problem is authentication, image naming, registry access, or image availability.

# 🗁 Debugging Pending Pods

A Pod remains in `Pending` when it has not completed the required setup to reach a running state.

Possible causes include:

* Insufficient CPU or memory.
* Node selector mismatch.
* Untolerated node taints.
* Unbound PersistentVolumeClaims.
* Scheduling constraints.
* Missing storage resources.
* Required node affinity cannot be satisfied.

Inspect the Pod:

```bash
kubectl describe pod web-app
```

Check node resources:

```bash
kubectl get nodes
```

Inspect node details:

```bash
kubectl describe node worker-01
```

Check PersistentVolumeClaims:

```bash
kubectl get pvc \
  --namespace production
```

A `FailedScheduling` event is a strong indicator that the scheduler cannot find a suitable node.

# 🗁 Debugging FailedScheduling

`FailedScheduling` means the Kubernetes scheduler cannot assign a Pod to an eligible node.

Common messages include:

```text
Insufficient cpu
Insufficient memory
node(s) had untolerated taint
node(s) didn't match Pod's node affinity
```

Inspect the Pod events:

```bash
kubectl describe pod web-app
```

Check available nodes:

```bash
kubectl get nodes -o wide
```

Inspect node taints:

```bash
kubectl describe nodes
```

Inspect resource allocation:

```bash
kubectl describe node worker-01
```

Check scheduling constraints:

```bash
kubectl get pod web-app -o yaml
```

Review:

* `resources.requests`
* `nodeSelector`
* `affinity`
* `tolerations`
* `topologySpreadConstraints`

Correct the scheduling requirements or provide suitable cluster capacity.

# 🗁 Debugging OOMKilled

`OOMKilled` indicates that a container was terminated because it exceeded an available memory limit or encountered memory pressure.

Inspect the container state:

```bash
kubectl describe pod web-app
```

Check termination information:

```bash
kubectl get pod web-app \
  -o jsonpath='{.status.containerStatuses[*].lastState.terminated.reason}'
```

Inspect memory usage:

```bash
kubectl top pod web-app
```

Inspect container-specific resource usage:

```bash
kubectl top pod web-app --containers
```

Example resource configuration:

```yaml
resources:
  requests:
    memory: 256Mi

  limits:
    memory: 512Mi
```

If the application legitimately needs more memory, adjust its limit based on observed workload requirements.

Also investigate:

* Memory leaks.
* Large in-memory data structures.
* Unbounded caches.
* Excessive concurrency.
* Unexpected traffic spikes.

Increasing memory limits without investigating application behavior can hide the underlying problem.

# 🗁 Debugging CPU Throttling

CPU throttling occurs when a container reaches its configured CPU limit and the kernel restricts its CPU execution time.

Inspect CPU usage:

```bash
kubectl top pod web-app --containers
```

Inspect configured resources:

```bash
kubectl get pod web-app -o yaml
```

Example:

```yaml
resources:
  requests:
    cpu: 250m

  limits:
    cpu: 500m
```

A CPU limit is enforced by the container runtime and Linux kernel scheduling controls.

CPU throttling can cause:

* Increased application latency.
* Slow request processing.
* Delayed background jobs.
* Failed health probes under heavy load.

Review actual CPU consumption, throttling metrics, application latency, and workload patterns before adjusting resource limits.

# 🗁 Debugging Pod Readiness

A Pod can be running while still not being ready to receive traffic.

Check readiness:

```bash
kubectl get pods
```

Inspect Pod conditions:

```bash
kubectl describe pod web-app
```

Inspect readiness probe configuration:

```bash
kubectl get pod web-app -o yaml
```

Example readiness probe:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080

  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

Common causes of readiness failures:

* Incorrect HTTP endpoint.
* Wrong container port.
* Application initialization is incomplete.
* Dependency services are unavailable.
* Probe timeout is too short.
* Application returns an unsuccessful HTTP status.

A failed readiness probe removes the Pod from the ready endpoints of matching Services, but does not automatically restart the container.

# 🗁 Debugging Liveness Probe Failures

A liveness probe determines whether a container should be restarted.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080

  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

Inspect probe failures:

```bash
kubectl describe pod web-app
```

Look for events such as:

```text
Liveness probe failed
Container will be restarted
```

Possible causes:

* Application deadlock.
* Incorrect probe endpoint.
* Wrong port.
* Slow application startup.
* Excessively aggressive probe configuration.
* Resource starvation.

A liveness probe should detect a genuinely unhealthy process, not simply a temporarily slow response.

# 🗁 Debugging Startup Probe Failures

A startup probe gives slow-starting applications time to initialize before liveness and readiness checks become active.

Example:

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8080

  periodSeconds: 10
  failureThreshold: 30
```

With these settings, Kubernetes allows approximately five minutes for successful startup, assuming the probe runs every ten seconds.

If the startup probe repeatedly fails, Kubernetes restarts the container.

Startup probes are useful for:

* Applications with long initialization periods.
* JVM-based applications.
* Database initialization.
* Large applications that load substantial configuration.
* Applications performing startup migrations.

# 🗁 Debugging Environment Variables

Incorrect environment variables can prevent applications from starting.

Inspect configured environment variables:

```bash
kubectl describe pod web-app
```

Inspect the Pod specification:

```bash
kubectl get pod web-app -o yaml
```

Inspect ConfigMaps:

```bash
kubectl get configmaps \
  --namespace production
```

Inspect Secrets:

```bash
kubectl get secrets \
  --namespace production
```

Verify:

* Variable names.
* Variable values.
* ConfigMap references.
* Secret references.
* Required keys.
* Environment-specific configuration.

Example:

```yaml
env:
  - name: APP_ENV
    value: production

  - name: DATABASE_HOST
    valueFrom:
      configMapKeyRef:
        name: application-config
        key: database-host
```

Do not expose sensitive environment values in shared debugging output.

# 🗁 Debugging ConfigMap and Secret References

A Pod may fail to start if a required ConfigMap or Secret is missing or does not contain a referenced key.

Inspect Pod events:

```bash
kubectl describe pod web-app
```

List ConfigMaps:

```bash
kubectl get configmaps \
  --namespace production
```

List Secrets:

```bash
kubectl get secrets \
  --namespace production
```

Inspect ConfigMap keys:

```bash
kubectl describe configmap application-config \
  --namespace production
```

Inspect Secret metadata and keys without printing decoded values:

```bash
kubectl describe secret database-credentials \
  --namespace production
```

Verify that the referenced object and key exist in the same namespace as the Pod.

# 🗁 Debugging Volume Mount Failures

A Pod may fail when Kubernetes cannot attach or mount a required volume.

Common causes:

* PersistentVolumeClaim does not exist.
* PersistentVolumeClaim is not bound.
* Storage backend is unavailable.
* Access mode conflicts.
* Filesystem errors.
* Incorrect mount configuration.
* Node storage driver problems.

Inspect the Pod:

```bash
kubectl describe pod web-app
```

Inspect PersistentVolumeClaims:

```bash
kubectl get pvc \
  --namespace production
```

Inspect PersistentVolumes:

```bash
kubectl get pv
```

Inspect storage events:

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

Look for events such as:

```text
FailedMount
FailedAttachVolume
Unable to attach or mount volumes
```

Investigate the storage system and volume configuration before deleting or recreating claims.

# 🗁 Debugging Pod Networking

Applications inside Pods may fail because of network configuration or connectivity problems.

Common causes:

* Incorrect Service configuration.
* NetworkPolicy restrictions.
* DNS resolution failures.
* CNI plugin problems.
* Incorrect container listening address.
* Firewall rules.
* Application port mismatches.

Inspect Pod IP:

```bash
kubectl get pod web-app -o wide
```

Inspect network configuration:

```bash
kubectl describe pod web-app
```

Test connectivity from a running container:

```bash
kubectl exec -it web-app -- sh
```

Inside the container:

```bash
ip addr
```

```bash
ip route
```

```bash
nslookup kubernetes.default
```

If diagnostic utilities are missing from the application image, use a dedicated debugging container or ephemeral debugging container.

# 🗁 Executing Commands Inside a Pod

The `kubectl exec` command runs a process inside a container.

Open an interactive shell:

```bash
kubectl exec -it web-app -- sh
```

Execute a command:

```bash
kubectl exec web-app -- ps aux
```

Inspect files:

```bash
kubectl exec web-app -- ls -la /app
```

Check environment variables:

```bash
kubectl exec web-app -- printenv
```

For a multi-container Pod:

```bash
kubectl exec -it web-app \
  -c application \
  -- sh
```

The command requires the target container to be running and the requested executable to exist in the image.

# 🗁 Debugging with Ephemeral Containers

An ephemeral container can be added to an existing Pod for temporary troubleshooting.

This is useful when the application image lacks tools such as:

* `curl`
* `wget`
* `nslookup`
* `dig`
* `tcpdump`
* `ip`
* `ss`

Example:

```bash
kubectl debug -it web-app \
  --image=busybox:1.36 \
  --target=application
```

A network diagnostic image can provide additional utilities:

```bash
kubectl debug -it web-app \
  --image=nicolaka/netshoot \
  --target=application
```

Ephemeral containers are useful for debugging distroless and minimal application images.

They have limitations:

* They are temporary diagnostic containers.
* They cannot be configured like ordinary application containers in every respect.
* They are not a replacement for normal workload containers.
* Their availability depends on Kubernetes version and cluster configuration.

# 🗁 Creating a Debugging Pod

When a target Pod cannot be accessed or lacks diagnostic tools, create a separate temporary Pod.

Example:

```bash
kubectl run network-debug \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- sh
```

For a more complete networking toolkit:

```bash
kubectl run network-debug \
  --image=nicolaka/netshoot \
  --restart=Never \
  --rm -it \
  -- bash
```

From the debugging Pod, test DNS and service connectivity:

```bash
nslookup kubernetes.default
```

```bash
curl http://web-service.production.svc.cluster.local
```

Delete any diagnostic resources that were created without automatic cleanup.

# 🗁 Debugging Pod Security Problems

Security restrictions can prevent containers from starting or accessing required resources.

Potential causes:

* Incorrect user or group IDs.
* Read-only root filesystem.
* Missing Linux capabilities.
* Pod Security Admission restrictions.
* SecurityContext misconfiguration.
* ServiceAccount permission problems.

Inspect security settings:

```bash
kubectl get pod web-app -o yaml
```

Review:

* `securityContext`
* `runAsUser`
* `runAsGroup`
* `runAsNonRoot`
* `readOnlyRootFilesystem`
* `allowPrivilegeEscalation`
* `capabilities`
* `serviceAccountName`

Example:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  runAsGroup: 1000
  seccompProfile:
    type: RuntimeDefault
```

Resolve permission problems by correcting application file ownership, container configuration, or required access rather than unnecessarily granting privileged access.

# 🗁 Debugging Pod Evictions

Kubernetes may evict Pods when a node experiences resource pressure.

Common node conditions include:

* `MemoryPressure`
* `DiskPressure`
* `PIDPressure`

Inspect Pod status:

```bash
kubectl get pods -o wide
```

Inspect node conditions:

```bash
kubectl describe node worker-01
```

Inspect events:

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

Inspect resource usage:

```bash
kubectl top nodes
```

```bash
kubectl top pods --all-namespaces
```

Possible corrective actions:

* Reduce excessive resource consumption.
* Configure appropriate resource requests.
* Remove unnecessary workloads.
* Increase available node capacity.
* Investigate node filesystem usage.
* Review eviction thresholds and workload priorities.

# 🗁 Debugging Restart Counts

A rising restart count can indicate repeated container failures.

List Pods:

```bash
kubectl get pods
```

Display restart counts:

```bash
kubectl get pods \
  -o custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[*].restartCount
```

Inspect container states:

```bash
kubectl describe pod web-app
```

Investigate:

* Application crashes.
* OOMKilled events.
* Liveness probe failures.
* Startup probe failures.
* Node instability.
* Runtime errors.

A restart count is a diagnostic signal, not proof that the application is currently unhealthy.

# 🗁 Debugging Pod Deletion and Termination

A Pod may remain in `Terminating` when Kubernetes cannot complete its deletion process.

Possible causes:

* Application does not exit gracefully.
* Long-running shutdown hooks.
* Unresponsive kubelet.
* Volume unmount problems.
* Finalizers.
* Node connectivity problems.

Inspect the Pod:

```bash
kubectl describe pod web-app
```

Inspect deletion metadata:

```bash
kubectl get pod web-app -o yaml
```

Review:

* `metadata.deletionTimestamp`
* `metadata.finalizers`
* `spec.terminationGracePeriodSeconds`
* Container shutdown behavior.

Force deletion should not be the first troubleshooting step because it can leave processes or resources in an inconsistent state.

# 🗁 Debugging Pods with kubectl get -o yaml

The full Pod manifest provides detailed information about desired and observed state.

```bash
kubectl get pod web-app -o yaml
```

Important fields include:

```yaml
metadata:
  name: web-app
  namespace: production

spec:
  containers:
    - name: application
      image: nginx:1.28

status:
  phase: Running

  conditions:
    - type: Ready
      status: "True"

  containerStatuses:
    - name: application
      ready: true
      restartCount: 0
      state:
        running:
          startedAt: "2026-11-29T08:00:00Z"
```

Compare the desired configuration in `spec` with the observed information in `status`.

# 🗁 Useful Pod Debugging Commands

| Command | Purpose |
|---|---|
| `kubectl get pods` | List Pods |
| `kubectl get pods -o wide` | Show additional Pod details |
| `kubectl describe pod NAME` | Inspect Pod details and events |
| `kubectl logs NAME` | View container logs |
| `kubectl logs NAME --previous` | View previous container logs |
| `kubectl logs NAME -c CONTAINER` | View a specific container's logs |
| `kubectl exec -it NAME -- sh` | Open a shell |
| `kubectl get events` | Inspect cluster events |
| `kubectl get pod NAME -o yaml` | Inspect the full Pod manifest |
| `kubectl top pod NAME` | View resource usage |
| `kubectl debug` | Add temporary debugging containers |
| `kubectl delete pod NAME` | Delete a Pod |

# 🗁 Practical Lab: Debug a CrashLoopBackOff Pod

Create a Deployment with an invalid command:

```bash
kubectl create deployment broken-app \
  --image=busybox:1.36 \
  -- /bin/sh -c "nonexistent-command"
```

Inspect the Deployment's Pods:

```bash
kubectl get pods
```

Wait for the container to enter a restarting state.

Inspect details:

```bash
kubectl describe pod \
  -l app=broken-app
```

Inspect previous logs:

```bash
kubectl logs \
  -l app=broken-app \
  --all-containers=true \
  --previous
```

Identify the invalid command as the root cause.

Correct the Deployment:

```bash
kubectl set command deployment/broken-app \
  -- /bin/sh -c "sleep 3600"
```

Verify the new Pod:

```bash
kubectl rollout status deployment/broken-app
```

```bash
kubectl get pods
```

The exercise demonstrates how to identify a container startup failure through Pod status, events, and logs.

# 🗁 Practical Lab: Debug an Image Pull Failure

Create a Deployment using a nonexistent image tag:

```bash
kubectl create deployment image-test \
  --image=nginx:nonexistent-tag
```

Inspect the Pod:

```bash
kubectl get pods
```

Describe it:

```bash
kubectl describe pod \
  -l app=image-test
```

Inspect the Events section and identify the image pull error.

Correct the image:

```bash
kubectl set image deployment/image-test \
  nginx=nginx:1.28
```

Verify:

```bash
kubectl rollout status deployment/image-test
```

```bash
kubectl get pods
```

# 🗁 Practical Lab: Debug an OOMKilled Container

Create a Pod with a small memory limit:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: memory-test

spec:
  containers:
    - name: memory-test
      image: polinux/stress

      args:
        - "--vm"
        - "1"
        - "--vm-bytes"
        - "200M"
        - "--vm-hang"
        - "1"

      resources:
        requests:
          memory: 32Mi

        limits:
          memory: 64Mi
```

Save the file as `memory-test.yaml`.

Create the Pod:

```bash
kubectl apply -f memory-test.yaml
```

Inspect its status:

```bash
kubectl get pod memory-test
```

Inspect termination information:

```bash
kubectl describe pod memory-test
```

The container may be terminated with an `OOMKilled` reason when it exceeds its memory limit.

Remove the test resource:

```bash
kubectl delete pod memory-test
```

# 🗁 Pod Debugging Best Practices

* Start with `kubectl get pods`.
* Use `kubectl describe pod` to inspect conditions and events.
* Check current and previous container logs.
* Identify the failing container in multi-container Pods.
* Inspect scheduling constraints and node capacity.
* Verify image names, tags, and registry credentials.
* Review resource requests and limits.
* Check readiness, liveness, and startup probes.
* Verify ConfigMap and Secret references.
* Investigate PersistentVolume and mount errors.
* Use ephemeral containers for minimal application images.
* Compare desired and observed Pod configuration.
* Avoid deleting resources before collecting useful diagnostic information.
* Apply the smallest corrective change that addresses the root cause.
* Verify the recovery after applying a fix.
* Remove temporary debugging resources when finished.

# 🗁 Key Takeaways

* Pod debugging identifies failures in scheduling, initialization, execution, and readiness.
* `kubectl get pods` provides an initial health overview.
* `kubectl describe pod` exposes detailed status and events.
* `kubectl logs` helps diagnose application failures.
* `kubectl logs --previous` retrieves logs from the previous container instance.
* `CrashLoopBackOff` indicates repeated container failures and restart backoff.
* `ImagePullBackOff` indicates image retrieval problems.
* `FailedScheduling` indicates that the scheduler cannot place a Pod.
* `OOMKilled` indicates memory-related container termination.
* Probe failures can prevent readiness or trigger restarts.
* Volume, networking, configuration, and security problems can prevent successful startup.
* `kubectl exec` and `kubectl debug` provide interactive troubleshooting capabilities.
* Effective debugging requires identifying the root cause and verifying the corrective action.
