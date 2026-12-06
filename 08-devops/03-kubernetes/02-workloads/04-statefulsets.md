# Kubernetes StatefulSets

A StatefulSet is a Kubernetes workload resource designed to manage stateful applications that require stable identities, persistent storage, and predictable deployment or scaling behavior.

Unlike Deployments, which manage interchangeable Pods, StatefulSets maintain unique identities for their Pods.

StatefulSets are commonly used for databases, distributed storage systems, message brokers, and clustered applications that require stable network identities or persistent data.

# 🗁 What Is a StatefulSet?

A StatefulSet manages Pods that require persistent identity and storage.

Each Pod receives:

* A stable, unique ordinal identity.
* A predictable network hostname.
* An associated persistent volume claim when configured.
* An ordered lifecycle when using the default management policies.

For example, a StatefulSet named `database` with three replicas creates Pods named:

```text
database-0
database-1
database-2
```

These identities remain associated with their respective StatefulSet positions even when Pods are recreated.

StatefulSets are useful when application instances cannot be treated as completely interchangeable.

# 🗁 StatefulSet Architecture

A StatefulSet manages Pods and their associated storage claims.

```mermaid id="a9k2df"
flowchart TB
    S["StatefulSet: database"]

    S --> P0["database-0"]
    S --> P1["database-1"]
    S --> P2["database-2"]

    P0 --> V0[("PVC: data-database-0")]
    P1 --> V1[("PVC: data-database-1")]
    P2 --> V2[("PVC: data-database-2")]
```

Each Pod can have its own persistent storage.

When a Pod is recreated, Kubernetes can reattach its corresponding persistent volume claim, subject to storage and scheduling constraints.

# 🗁 StatefulSet vs Deployment

Deployments and StatefulSets manage application workloads differently.

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod identity | Generally interchangeable | Stable and unique |
| Pod naming | Generated names | Predictable ordinal names |
| Network identity | Usually through a Service | Can use stable per-Pod DNS |
| Storage | Often shared or externally configured | Supports per-Pod persistent claims |
| Scaling order | Generally parallel or rolling | Ordered by default |
| Pod replacement | New Pod with a new generated name | Recreated with the same ordinal identity |
| Typical workloads | Stateless applications | Stateful applications |

Use a Deployment when replicas are interchangeable.

Use a StatefulSet when application instances require stable identity, persistent storage associations, or ordered lifecycle management.

# 🗁 StatefulSet Components

A StatefulSet commonly works with several Kubernetes resources.

**Headless Service**

Provides stable DNS identities for individual StatefulSet Pods.

**PersistentVolumeClaim**

Requests persistent storage for a Pod.

**PersistentVolume**

Represents storage available to Kubernetes.

**StorageClass**

Defines how persistent storage can be dynamically provisioned.

**StatefulSet**

Manages the desired number of stateful Pod replicas.

```mermaid id="t7mpxq"
flowchart TB
    S["StatefulSet"]
    H["Headless Service"]
    P["Stateful Pods"]
    C["PersistentVolumeClaims"]
    V["PersistentVolumes"]
    SC["StorageClass"]

    S --> P
    S --> H
    P --> C
    C --> V
    SC -. "Provisioning" .-> V
```

A StatefulSet does not automatically provide a database replication protocol or data consistency mechanism. Those responsibilities belong to the application and its architecture.

# 🗁 Creating a Headless Service

StatefulSets commonly use a headless Service to provide stable DNS records for their Pods.

A headless Service is created by setting `clusterIP: None`.

Example:

```yaml id="k29v3d"
apiVersion: v1
kind: Service

metadata:
  name: database
  labels:
    app: database

spec:
  clusterIP: None

  selector:
    app: database

  ports:
    - name: database
      port: 5432
      targetPort: 5432
```

Save the configuration as `database-service.yaml`.

Create the Service:

```bash id="5k9d2m"
kubectl apply -f database-service.yaml
```

Verify it:

```bash id="j8q7wl"
kubectl get service database
```

The headless Service does not allocate a cluster virtual IP. DNS can return the addresses of matching Pods.

# 🗁 Creating a StatefulSet

A StatefulSet manifest defines the application replicas, Pod template, governing Service, and persistent storage requirements.

Example:

```yaml id="e2v8kx"
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: web

spec:
  serviceName: web
  replicas: 3

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
              name: web
```

The `serviceName` field identifies the governing Service used for the StatefulSet's network identity.

The referenced Service should normally be a headless Service.

# 🗁 StatefulSet YAML Structure

Important StatefulSet fields include:

| Field | Purpose |
|---|---|
| apiVersion | Defines the Kubernetes API version |
| kind | Specifies StatefulSet |
| metadata | Defines resource identity |
| spec.serviceName | Defines the governing Service |
| spec.replicas | Specifies desired Pod replicas |
| spec.selector | Identifies managed Pods |
| spec.template | Defines the Pod configuration |
| spec.volumeClaimTemplates | Defines per-Pod persistent volume claims |
| spec.podManagementPolicy | Controls Pod creation and deletion ordering |
| spec.updateStrategy | Controls Pod update behavior |
| spec.revisionHistoryLimit | Controls retained ControllerRevisions |

The selector must match the labels in the Pod template.

# 🗁 StatefulSet Pod Identity

StatefulSet Pods receive stable ordinal identities.

For a StatefulSet named `web` with three replicas:

```text
web-0
web-1
web-2
```

The ordinal starts at zero by default.

Inspect the Pods:

```bash id="q1n3mb"
kubectl get pods
```

A Pod may be deleted and recreated, but the replacement retains the same StatefulSet name and ordinal.

The Pod UID and IP address can change.

This stable identity is important for distributed applications that associate particular roles or data with specific instances.

# 🗁 StatefulSet Network Identity

A StatefulSet uses a governing Service to provide predictable DNS identities.

A Pod DNS name commonly follows this structure:

```text
<pod-name>.<service-name>.<namespace>.svc.<cluster-domain>
```

For example:

```text
web-0.web.default.svc.cluster.local
```

The exact cluster domain may differ from `cluster.local`.

A headless Service provides DNS records for individual Pods, allowing applications to address specific StatefulSet members.

Check Service details:

```bash id="m7g1hf"
kubectl get service web
```

Inspect Pod DNS-related configuration:

```bash id="b6u1pa"
kubectl get pods -o wide
```

DNS records depend on the Service selector, Pod readiness, and DNS configuration.

# 🗁 StatefulSet Persistent Storage

StatefulSets commonly use `volumeClaimTemplates` to create a separate PersistentVolumeClaim for each Pod.

Example:

```yaml id="p3u8rm"
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: database

spec:
  serviceName: database
  replicas: 3

  selector:
    matchLabels:
      app: database

  template:
    metadata:
      labels:
        app: database

    spec:
      containers:
        - name: database
          image: postgres:17

          volumeMounts:
            - name: database-storage
              mountPath: /var/lib/postgresql/data

  volumeClaimTemplates:
    - metadata:
        name: database-storage

      spec:
        accessModes:
          - ReadWriteOnce

        resources:
          requests:
            storage: 5Gi
```

Kubernetes creates a separate claim for each Pod.

The resulting claims follow a naming pattern:

```text
database-storage-database-0
database-storage-database-1
database-storage-database-2
```

Each claim is associated with its corresponding Pod identity.

The example demonstrates the storage structure. Production PostgreSQL deployments also require appropriate credentials, database configuration, backups, security settings, and replication architecture.

# 🗁 Persistent Volume Claim Retention

StatefulSets use persistent volume claims to preserve data across Pod recreation.

By default, deleting a StatefulSet does not automatically delete its associated PVCs.

This helps protect application data from accidental removal.

The `persistentVolumeClaimRetentionPolicy` field can control PVC behavior when a StatefulSet is deleted or scaled down.

Example:

```yaml id="v4n9hc"
spec:
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
```

Supported retention actions include:

| Policy | Behavior |
|---|---|
| Retain | Keep the PVC |
| Delete | Delete the PVC |

The policy must be supported by the Kubernetes cluster version and enabled API behavior.

Retaining a PVC does not guarantee that the underlying storage is backed up or protected against infrastructure failure.

# 🗁 StatefulSet Pod Management Policy

The `podManagementPolicy` field controls how StatefulSet Pods are created and deleted.

Two policies are available.

**OrderedReady**

This is the default policy.

Pods are created sequentially according to ordinal order.

For example:

```text
database-0
database-1
database-2
```

The next Pod is normally created after the previous Pod becomes ready.

When scaling down, Pods are terminated in reverse ordinal order.

**Parallel**

Allows Pods to be created or terminated without waiting for the preceding ordinal Pod to become ready or terminate.

Example:

```yaml id="a7m2vn"
spec:
  podManagementPolicy: Parallel
```

Comparison:

| Policy | Behavior |
|---|---|
| OrderedReady | Ordered Pod creation and deletion |
| Parallel | Pod creation and deletion can happen concurrently |

Choose the policy according to application startup dependencies and cluster requirements.

# 🗁 StatefulSet Update Strategy

StatefulSets support two primary update strategies.

**RollingUpdate**

Gradually updates StatefulSet Pods.

**OnDelete**

Updates existing Pods only after they are manually deleted.

Example:

```yaml id="f8m2jx"
spec:
  updateStrategy:
    type: RollingUpdate
```

With the default RollingUpdate behavior, Pods are updated in reverse ordinal order.

For example:

```text
database-2
database-1
database-0
```

The controller generally waits for each updated Pod to become ready before proceeding to the next one.

This behavior helps preserve ordered application lifecycle management.

# 🗁 Partitioned Rolling Updates

A StatefulSet supports partitioned rolling updates.

A partition determines the minimum ordinal that receives an automatic update during a RollingUpdate.

Example:

```yaml id="h9n3cw"
spec:
  updateStrategy:
    type: RollingUpdate

    rollingUpdate:
      partition: 2
```

For a StatefulSet with five replicas:

```text
database-0
database-1
database-2
database-3
database-4
```

Only Pods with ordinals greater than or equal to `2` are automatically updated.

This means:

* `database-0` remains on the old template.
* `database-1` remains on the old template.
* `database-2` receives the new template.
* `database-3` receives the new template.
* `database-4` receives the new template.

Partitioning is useful for controlled updates and canary-style testing of stateful workloads.

# 🗁 StatefulSet Scaling

Scaling changes the number of StatefulSet Pods.

Scale to five replicas:

```bash id="d3f7ks"
kubectl scale statefulset web --replicas=5
```

Scale down to two replicas:

```bash id="n8q2yu"
kubectl scale statefulset web --replicas=2
```

Check the result:

```bash id="b4z1mt"
kubectl get statefulsets
```

With the default OrderedReady policy, Pods are normally created in ascending order and removed in descending order.

Scaling down does not automatically delete the corresponding PVCs under the default retention behavior.

# 🗁 StatefulSet Rolling Updates

A StatefulSet can be updated by changing its Pod template.

For example, update the container image:

```bash id="m5q7ne"
kubectl set image statefulset/web \
  nginx=nginx:1.27
```

Check rollout status:

```bash id="p2r6va"
kubectl rollout status statefulset/web
```

Inspect the StatefulSet:

```bash id="x7c4jw"
kubectl describe statefulset web
```

Check the Pod images:

```bash id="u3k9fd"
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.containers[0].image}{"\n"}{end}'
```

StatefulSet updates should account for application-level compatibility, data consistency, and member replacement requirements.

# 🗁 StatefulSet Rollback

StatefulSets maintain revision history through ControllerRevision objects.

Inspect the rollout history:

```bash id="t9v4cx"
kubectl rollout history statefulset/web
```

Undo the latest update:

```bash id="r6m2bk"
kubectl rollout undo statefulset/web
```

Check the rollout:

```bash id="k8q3zf"
kubectl rollout status statefulset/web
```

StatefulSet rollback has important operational limitations. In some failed rolling update scenarios, reverting the template alone may not be sufficient because previously failed Pods can retain the broken revision.

Affected Pods may need to be manually deleted after correcting the template so the StatefulSet controller recreates them using the desired configuration.

Rollback also does not reverse database migrations or restore previously modified application data.

# 🗁 StatefulSet Readiness and Availability

StatefulSets monitor the readiness of their Pods.

A Pod can be running without being ready.

Readiness probes help determine when a stateful application instance is ready to participate in the application cluster.

Example:

```yaml id="k7w4dp"
readinessProbe:
  tcpSocket:
    port: 5432
  initialDelaySeconds: 10
  periodSeconds: 5
```

For production databases, a TCP connection check may be insufficient. An application-specific readiness endpoint or command should verify that the database is actually ready to serve requests.

Inspect StatefulSet status:

```bash id="n5u2jw"
kubectl get statefulset database
```

Inspect Pod readiness:

```bash id="h2f9az"
kubectl get pods -o wide
```

# 🗁 StatefulSet Scheduling

StatefulSet Pods are scheduled using the same Kubernetes scheduling mechanisms as other Pods.

Scheduling can consider:

* CPU and memory requests.
* Node selectors.
* Node affinity.
* Pod affinity and anti-affinity.
* Taints and tolerations.
* Persistent volume topology.
* Storage availability.

Example:

```yaml id="w6q2nc"
spec:
  template:
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100

              podAffinityTerm:
                topologyKey: kubernetes.io/hostname

                labelSelector:
                  matchLabels:
                    app: database
```

This configuration prefers scheduling matching database Pods on different nodes.

For production stateful workloads, consider failure domains, storage topology, replication requirements, and recovery behavior.

# 🗁 StatefulSet Resource Configuration

Resource requests and limits should be configured for stateful application containers.

Example:

```yaml id="e4m8bx"
spec:
  template:
    spec:
      containers:
        - name: database
          image: postgres:17

          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"

            limits:
              cpu: "2"
              memory: "2Gi"
```

The values should be based on application workload characteristics and performance requirements.

Database workloads are particularly sensitive to memory allocation, CPU throttling, disk performance, and storage capacity.

# 🗁 StatefulSet Management Commands

Common kubectl commands:

| Command | Purpose |
|---|---|
| `kubectl get statefulsets` | List StatefulSets |
| `kubectl get sts` | Short form for listing StatefulSets |
| `kubectl describe sts NAME` | Display StatefulSet details |
| `kubectl apply -f FILE.yaml` | Apply a StatefulSet manifest |
| `kubectl scale sts NAME --replicas=N` | Change replica count |
| `kubectl edit sts NAME` | Edit StatefulSet configuration |
| `kubectl rollout status sts/NAME` | Check rollout progress |
| `kubectl rollout history sts/NAME` | Inspect revision history |
| `kubectl rollout undo sts/NAME` | Roll back an update |
| `kubectl get pvc` | List persistent volume claims |
| `kubectl get pv` | List persistent volumes |
| `kubectl delete sts NAME` | Delete a StatefulSet |

Inspect all related resources:

```bash id="q4n8mf"
kubectl get sts,pods,svc,pvc
```

# 🗁 StatefulSet Troubleshooting

StatefulSet problems can involve scheduling, storage provisioning, DNS, application startup, or update ordering.

Common problems:

| Problem | Possible Cause |
|---|---|
| Pod remains Pending | Insufficient resources or storage provisioning failure |
| Pod remains ContainerCreating | Volume attachment or image retrieval issue |
| PVC remains Pending | No suitable PersistentVolume or StorageClass |
| Pod cannot start | Application configuration or storage permissions |
| StatefulSet rollout stalls | An earlier ordinal Pod is not ready |
| Pod DNS does not resolve | Headless Service or DNS configuration problem |
| Volume attachment failure | Storage topology or access mode conflict |
| Data is unavailable after recreation | Incorrect storage association or storage failure |

**List StatefulSets**

```bash id="x3f7nq"
kubectl get statefulsets
```

**Inspect a StatefulSet**

```bash id="r8v2mc"
kubectl describe statefulset database
```

**Inspect Pods**

```bash id="c5w9zd"
kubectl get pods -o wide
```

**Inspect persistent claims**

```bash id="m6q1yk"
kubectl get pvc
```

**Inspect persistent volumes**

```bash id="v9b3tw"
kubectl get pv
```

**Inspect Pod events**

```bash id="p2j8xf"
kubectl describe pod database-0
```

**Check application logs**

```bash id="w4n7az"
kubectl logs database-0
```

**Inspect namespace events**

```bash id="k1m5qd"
kubectl get events --sort-by=.metadata.creationTimestamp
```

When troubleshooting stateful workloads, inspect storage and application logs before deleting resources that may contain important data.

# 🗁 StatefulSet Best Practices

* Use StatefulSets when stable Pod identity is required.
* Use Deployments for interchangeable stateless application replicas.
* Create an appropriate headless Service.
* Configure persistent storage for durable application data.
* Use separate PVCs for independent stateful replicas when required.
* Define CPU and memory requests and limits.
* Configure readiness, liveness, and startup probes appropriately.
* Use stable container image versions.
* Plan storage capacity and expansion.
* Implement regular backups and test restoration procedures.
* Understand PVC retention behavior before deleting or scaling down.
* Consider node and storage failure domains.
* Use anti-affinity when replicas should be distributed across nodes.
* Plan application-level replication and recovery separately from Kubernetes Pod management.
* Test rolling updates and rollback procedures before production use.
* Monitor storage utilization, latency, and application health.

# 🗁 Practical StatefulSet Exercise

Create a StatefulSet with persistent storage and inspect its behavior.

**Step 1: Create a namespace**

```bash id="g2k6vt"
kubectl create namespace statefulset-lab
```

**Step 2: Create a headless Service**

Save the following configuration as `web-service.yaml`.

```yaml id="n7f3xw"
apiVersion: v1
kind: Service

metadata:
  name: web
  namespace: statefulset-lab

spec:
  clusterIP: None

  selector:
    app: nginx

  ports:
    - name: web
      port: 80
      targetPort: 80
```

**Step 3: Apply the Service**

```bash id="u4p9cz"
kubectl apply -f web-service.yaml
```

**Step 4: Create a StatefulSet**

Save the following configuration as `web-statefulset.yaml`.

```yaml id="j5r8nd"
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: web
  namespace: statefulset-lab

spec:
  serviceName: web
  replicas: 3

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
          image: nginx:stable

          ports:
            - containerPort: 80
              name: web

          volumeMounts:
            - name: web-data
              mountPath: /usr/share/nginx/html

  volumeClaimTemplates:
    - metadata:
        name: web-data

      spec:
        accessModes:
          - ReadWriteOnce

        resources:
          requests:
            storage: 1Gi
```

This exercise requires a cluster with a suitable StorageClass or manually provisioned PersistentVolumes.

**Step 5: Apply the StatefulSet**

```bash id="v6q2km"
kubectl apply -f web-statefulset.yaml
```

**Step 6: Inspect the StatefulSet**

```bash id="c3n8wy"
kubectl get statefulsets -n statefulset-lab
```

**Step 7: Inspect Pod identities**

```bash id="f8m2qx"
kubectl get pods -n statefulset-lab
```

Expected Pod names:

```text id="a7v4kp"
web-0
web-1
web-2
```

**Step 8: Inspect persistent volume claims**

```bash id="z2n5jd"
kubectl get pvc -n statefulset-lab
```

Expected claim names:

```text id="w6c3ra"
web-data-web-0
web-data-web-1
web-data-web-2
```

**Step 9: Delete one Pod**

```bash id="q9m4xf"
kubectl delete pod web-1 -n statefulset-lab
```

Inspect the Pods again:

```bash id="h5t8vn"
kubectl get pods -n statefulset-lab
```

Kubernetes recreates the Pod using the same ordinal identity.

**Step 10: Inspect the headless Service**

```bash id="p3x7kw"
kubectl get service web -n statefulset-lab
```

**Step 11: Scale the StatefulSet**

```bash id="r4y8mn"
kubectl scale statefulset web \
  --replicas=4 \
  -n statefulset-lab
```

Inspect the result:

```bash id="d9k2fv"
kubectl get pods -n statefulset-lab
```

**Step 12: Inspect storage associations**

```bash id="b6w3zt"
kubectl get pvc -n statefulset-lab
```

**Step 13: Scale down**

```bash id="m8q5jx"
kubectl scale statefulset web \
  --replicas=2 \
  -n statefulset-lab
```

Inspect the remaining Pods and claims:

```bash id="v2n7cp"
kubectl get pods,pvc -n statefulset-lab
```

Under the default PVC retention behavior, claims for scaled-down Pods are retained.

**Step 14: Clean up**

```bash id="x4j9bw"
kubectl delete namespace statefulset-lab
```

Namespace deletion also deletes namespaced PVC objects. The fate of the underlying persistent volumes and storage depends on their reclaim policies and storage implementation.

# 🗁 Summary

A StatefulSet is a Kubernetes workload resource designed for applications requiring stable identities, persistent storage, and predictable Pod lifecycle behavior.

Important StatefulSet concepts include:

* StatefulSet architecture.
* Deployment and StatefulSet differences.
* Headless Services.
* Stable Pod identities.
* PersistentVolumeClaims and PersistentVolumes.
* PVC retention policies.
* OrderedReady and Parallel management.
* Rolling updates and partitioned updates.
* Scaling and rollback.
* Scheduling and resource configuration.
* Troubleshooting and operational best practices.

StatefulSets provide Kubernetes with a structured way to manage stateful workloads, while application-level replication, consistency, backup, and recovery remain separate responsibilities.
