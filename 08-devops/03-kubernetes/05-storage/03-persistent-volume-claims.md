# Kubernetes PersistentVolumeClaims

A PersistentVolumeClaim (PVC) is a request for storage made by a Kubernetes application.

It allows developers to request storage without needing to know the details of the underlying storage infrastructure.

Kubernetes uses PersistentVolumeClaims to connect Pods with PersistentVolumes.

A PVC specifies storage requirements such as capacity, access modes, volume mode, and StorageClass. Kubernetes then attempts to find or provision storage that satisfies those requirements.

PersistentVolumeClaims are a fundamental part of Kubernetes persistent storage management.

# 🗁 What Is a PersistentVolumeClaim?

A PersistentVolumeClaim is a namespaced Kubernetes resource that represents a request for persistent storage.

Applications reference PVCs in their Pod specifications instead of directly referencing storage devices or PersistentVolumes.

Example:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: application-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi
```

This claim requests:

* `5Gi` of storage.
* Read-write access from a single node.
* A compatible PersistentVolume or dynamically provisioned volume.

A PVC remains independent of the lifecycle of an individual Pod.

# 🗁 Why PersistentVolumeClaims Are Needed

Without PVCs, application developers would need to understand the details of the storage infrastructure.

PVCs provide an abstraction between applications and storage provisioning.

Important benefits include:

* Storage requests are separated from storage implementation.
* Applications do not need to know physical disk details.
* Storage can be provisioned dynamically.
* Persistent storage can be reused across Pod replacements.
* Administrators can manage storage independently.
* Different applications can request different storage characteristics.

For example, a database application can request `20Gi` of persistent storage without knowing whether the storage comes from cloud disks, network storage, or another supported backend.

# 🗁 PersistentVolume and PersistentVolumeClaim Relationship

A PersistentVolume represents available storage.

A PersistentVolumeClaim requests storage.

```mermaid
flowchart TD
    A["Application Pod"] --> B["PersistentVolumeClaim"]
    B --> C{"Storage Available?"}
    C -->|"Yes"| D["PersistentVolume"]
    C -->|"No"| E["Dynamic Provisioning"]
    E --> D
    D --> F["Storage Backend"]
```

| Resource | Scope | Purpose |
|---|---|---|
| PersistentVolume | Cluster | Represents storage |
| PersistentVolumeClaim | Namespace | Requests storage |
| StorageClass | Cluster | Defines provisioning behavior |
| Pod | Namespace | Consumes storage through a PVC |

A PVC can bind to only one PersistentVolume at a time. A PersistentVolume can be bound to only one PVC at a time.

# 🗁 Creating a PersistentVolumeClaim

Create `application-pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: application-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi

  storageClassName: standard
```

Apply the configuration:

```bash
kubectl apply -f application-pvc.yaml
```

Inspect the claim:

```bash
kubectl get pvc
```

Describe it:

```bash
kubectl describe pvc application-pvc
```

The PVC may become `Bound` if a compatible volume is available or successfully provisioned.

If no matching storage is available, it may remain `Pending`.

# 🗁 PersistentVolumeClaim Specification

A PVC contains several important fields.

| Field | Description |
|---|---|
| `accessModes` | Requested access modes |
| `resources.requests.storage` | Requested storage capacity |
| `storageClassName` | Requested StorageClass |
| `volumeMode` | Filesystem or Block |
| `selector` | Selects matching PersistentVolumes |
| `volumeName` | Requests a specific PersistentVolume |
| `dataSource` | Specifies a supported source for volume population |
| `dataSourceRef` | References a supported source for volume population |

Not every field is required for every storage workflow.

# 🗁 Storage Capacity Requests

The `resources.requests.storage` field specifies the required storage capacity.

Example:

```yaml
resources:
  requests:
    storage: 20Gi
```

Kubernetes searches for a compatible PersistentVolume with sufficient capacity.

For example:

| Available PV | PVC Request | Capacity Match |
|---|---|---|
| 5Gi | 10Gi | No |
| 10Gi | 10Gi | Yes |
| 20Gi | 10Gi | Yes |
| 50Gi | 20Gi | Yes |

Kubernetes does not automatically split a single PVC across multiple PersistentVolumes.

A larger volume can satisfy a smaller request, but the PVC is bound to the entire PersistentVolume rather than receiving a separate partition of it.

# 🗁 Access Modes in PVCs

A PVC specifies the access modes required by an application.

**ReadWriteOnce**

```yaml
accessModes:
  - ReadWriteOnce
```

Allows read-write mounting from a single node.

**ReadOnlyMany**

```yaml
accessModes:
  - ReadOnlyMany
```

Requests read-only mounting from multiple nodes.

**ReadWriteMany**

```yaml
accessModes:
  - ReadWriteMany
```

Requests read-write mounting from multiple nodes.

**ReadWriteOncePod**

```yaml
accessModes:
  - ReadWriteOncePod
```

Requests read-write mounting by a single Pod across the cluster, with compatible CSI support.

The storage backend must support the requested access mode.

Access modes are not interchangeable, and selecting an unsupported mode can prevent a claim from binding.

# 🗁 Volume Modes in PVCs

PVCs support two volume modes.

**Filesystem**

```yaml
volumeMode: Filesystem
```

Requests storage exposed as a filesystem.

This is the default.

**Block**

```yaml
volumeMode: Block
```

Requests raw block storage.

A PVC and its matching PV must have compatible volume modes.

For raw block storage, the Pod uses `volumeDevices` rather than `volumeMounts`.

# 🗁 Binding a PVC to a PersistentVolume

Kubernetes automatically matches a PVC with a suitable PersistentVolume.

The binding process considers:

* Requested storage capacity.
* Access modes.
* Volume mode.
* StorageClass.
* Volume availability.
* PVC selectors.
* Requested volume name.
* Topology constraints.

A simplified example:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: application-pv

spec:
  capacity:
    storage: 10Gi

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual

  hostPath:
    path: /mnt/data/application
    type: DirectoryOrCreate
```

Create a matching PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: application-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi

  storageClassName: manual
```

The PVC requests `5Gi`, while the PV advertises `10Gi`.

The volume can satisfy the claim because its capacity is sufficient and its other matching requirements are compatible.

Apply both resources:

```bash
kubectl apply -f application-pv.yaml
kubectl apply -f application-pvc.yaml
```

Check the binding:

```bash
kubectl get pv,pvc
```

# 🗁 Binding to a Specific PersistentVolume

A PVC can request a particular PersistentVolume using `volumeName`.

Example:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: specific-pvc

spec:
  volumeName: application-pv

  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi

  storageClassName: manual
```

This requests the volume named `application-pv`.

The requested volume must still satisfy the claim's requirements and be eligible for binding.

Explicit volume selection is useful when storage has been provisioned manually and must be assigned to a particular application.

# 🗁 PVC Selectors

A PVC can use label selectors to find suitable PersistentVolumes.

Example:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: database-pv
  labels:
    storage-type: database

spec:
  capacity:
    storage: 20Gi

  accessModes:
    - ReadWriteOnce

  storageClassName: manual

  persistentVolumeReclaimPolicy: Retain

  hostPath:
    path: /mnt/data/database
    type: DirectoryOrCreate
```

Matching PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 10Gi

  storageClassName: manual

  selector:
    matchLabels:
      storage-type: database
```

The selector restricts matching to volumes with the specified label.

A PVC selector prevents dynamic provisioning. Kubernetes searches for an existing matching PersistentVolume instead.

# 🗁 Dynamic Volume Provisioning

Dynamic provisioning allows Kubernetes to create storage automatically when a PVC requests it.

It uses a StorageClass and a compatible provisioner.

The workflow is:

1. An administrator configures a StorageClass.
2. An application creates a PVC.
3. Kubernetes identifies the requested StorageClass.
4. The storage provisioner creates a volume.
5. Kubernetes creates a corresponding PersistentVolume.
6. The PVC becomes bound.
7. A Pod uses the claim.

```mermaid
flowchart TD
    A["Application Creates PVC"] --> B["Kubernetes Finds StorageClass"]
    B --> C["Storage Provisioner"]
    C --> D["Create Storage Backend"]
    D --> E["Create PersistentVolume"]
    E --> F["Bind PVC"]
    F --> G["Pod Uses Storage"]
```

Example PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 20Gi

  storageClassName: fast-storage
```

When a compatible StorageClass exists, Kubernetes can request storage automatically.

Dynamic provisioning is commonly used with cloud storage and CSI-based storage systems.

# 🗁 Using a PVC in a Pod

A Pod consumes persistent storage by referencing a PVC.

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
        - name: application-data
          mountPath: /app/data

  volumes:
    - name: application-data
      persistentVolumeClaim:
        claimName: application-pvc
```

The claim must exist in the same namespace as the Pod.

Kubernetes uses the PVC to identify and mount its bound PersistentVolume.

# 🗁 PVC with a Database Application

Databases require storage that survives Pod replacement.

For example, a PostgreSQL workload can use a PVC for its data directory.

Create `postgres-pvc.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 20Gi

  storageClassName: fast-storage
```

Create `postgres-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres

spec:
  containers:
    - name: postgres
      image: postgres:17

      env:
        - name: POSTGRES_PASSWORD
          value: example-password

      ports:
        - containerPort: 5432

      volumeMounts:
        - name: database-storage
          mountPath: /var/lib/postgresql/data

  volumes:
    - name: database-storage
      persistentVolumeClaim:
        claimName: postgres-data
```

Apply the resources:

```bash
kubectl apply -f postgres-pvc.yaml
kubectl apply -f postgres-pod.yaml
```

Inspect the claim and Pod:

```bash
kubectl get pvc
kubectl get pod postgres
```

This example demonstrates storage integration. A production database deployment should additionally use suitable Secrets, health checks, resource settings, backup procedures, and an appropriate workload controller.

# 🗁 PVC Lifecycle

A PVC has a lifecycle independent of the Pod that references it.

Common operations include:

* Creating a claim.
* Binding it to a volume.
* Using it from a Pod.
* Releasing it after claim deletion.
* Retaining or deleting the underlying storage according to the PV reclaim policy.

```mermaid
flowchart TD
    A["Create PVC"] --> B["Pending"]
    B --> C["Volume Provisioned or Found"]
    C --> D["Bound"]
    D --> E["Pod Uses PVC"]
    E --> F["Delete Pod"]
    F --> G["PVC Remains"]
    G --> H["Delete PVC"]
    H --> I["PV Reclaim Policy Applies"]
```

Deleting a Pod does not normally delete its PVC.

This separation allows replacement Pods to reuse the same persistent storage.

# 🗁 PVC Status Phases

PersistentVolumeClaims have several status phases.

| Phase | Description |
|---|---|
| `Pending` | Claim is waiting for a suitable volume or provisioning |
| `Bound` | Claim is bound to a PersistentVolume |
| `Lost` | Bound volume is no longer available |

Inspect claim status:

```bash
kubectl get pvc
```

Example:

```text
NAME              STATUS   VOLUME             CAPACITY   ACCESS MODES
application-pvc   Bound    application-pv     10Gi       RWO
```

A `Bound` claim indicates that Kubernetes has associated it with a PersistentVolume.

It does not guarantee that the underlying storage is currently healthy or that a Pod can mount it successfully.

# 🗁 PVC and StorageClass

The `storageClassName` field determines which StorageClass should be used.

Example:

```yaml
storageClassName: fast-storage
```

A PVC with this configuration requests storage from the `fast-storage` class.

A PVC can explicitly request no StorageClass:

```yaml
storageClassName: ""
```

This is different from omitting the field.

When the field is omitted, Kubernetes may assign the cluster's default StorageClass.

Inspect available StorageClasses:

```bash
kubectl get storageclass
```

Inspect the default StorageClass:

```bash
kubectl get storageclass \
  -o custom-columns=NAME:.metadata.name,DEFAULT:.metadata.annotations.storageclass\\.kubernetes\\.io/is-default-class
```

# 🗁 PVC Expansion

Some storage systems support increasing the capacity of an existing PVC.

The StorageClass must allow volume expansion:

```yaml
allowVolumeExpansion: true
```

A PVC can then request a larger capacity.

For example, an existing claim requests `10Gi`:

```yaml
resources:
  requests:
    storage: 10Gi
```

Update the request:

```yaml
resources:
  requests:
    storage: 20Gi
```

Apply the updated manifest:

```bash
kubectl apply -f application-pvc.yaml
```

Or patch the claim:

```bash
kubectl patch pvc application-pvc \
  -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'
```

Kubernetes requests expansion through the storage provisioner.

Important considerations:

* Storage expansion must be supported by the StorageClass and provisioner.
* PVC shrinking is not supported through normal PVC expansion.
* Filesystem resizing may occur online or require additional operations.
* The actual capacity should be verified after expansion.

Inspect the claim:

```bash
kubectl get pvc application-pvc
```

# 🗁 PVC Cloning

Some CSI storage drivers support creating a new PVC from an existing PVC.

This is called volume cloning.

Example:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-copy

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 20Gi

  storageClassName: fast-storage

  dataSource:
    name: database-data
    kind: PersistentVolumeClaim
    apiGroup: ""
```

This requests a new volume populated from the existing `database-data` claim.

Requirements include:

* Compatible CSI driver support.
* A supported source PVC.
* A compatible StorageClass.
* A target capacity meeting the driver's requirements.

Cloning is useful for creating development environments, testing database changes, and duplicating application storage.

It is not automatically a substitute for application-consistent database backups.

# 🗁 PVC Snapshots

Volume snapshots allow supported storage systems to capture a point-in-time representation of a volume.

Kubernetes snapshot functionality uses the VolumeSnapshot API, which is provided through the external CSI snapshot infrastructure.

A simplified example:

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: database-snapshot

spec:
  volumeSnapshotClassName: fast-snapshot
  source:
    persistentVolumeClaimName: database-data
```

This requests a snapshot of the PVC named `database-data`.

Snapshot support requires:

* The Kubernetes snapshot API CRDs.
* A compatible CSI snapshot controller.
* A VolumeSnapshotClass.
* A CSI driver that supports snapshots.

Inspect snapshots:

```bash
kubectl get volumesnapshots
```

Snapshots can support recovery workflows, but application consistency and backup retention requirements must also be addressed.

# 🗁 PVC Access from Multiple Pods

Multiple Pods can reference the same PVC, but the storage access mode and backend capabilities determine whether concurrent mounting is supported.

For example, a `ReadWriteMany` claim can support read-write access from multiple nodes when the storage backend provides that capability.

Example:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-storage

spec:
  accessModes:
    - ReadWriteMany

  resources:
    requests:
      storage: 50Gi

  storageClassName: shared-storage
```

Two Pods can reference the same claim:

```yaml
volumes:
  - name: shared-data
    persistentVolumeClaim:
      claimName: shared-storage
```

Both Pods can mount the shared volume when the storage backend and its access mode permit it.

Concurrent application writes still require suitable file locking and data consistency mechanisms.

# 🗁 PVC Deletion and Data Retention

Deleting a PVC can affect the associated PersistentVolume and underlying storage.

The result depends on the PersistentVolume reclaim policy.

| Reclaim Policy | Result After Claim Release |
|---|---|
| `Retain` | Volume and underlying storage are retained for manual management |
| `Delete` | Underlying storage is deleted when supported by the provisioner |
| `Recycle` | Deprecated and unsuitable for modern workflows |

Delete a claim:

```bash
kubectl delete pvc application-pvc
```

Before deleting a production PVC, verify:

* Whether the application still uses it.
* Whether a backup exists.
* The associated PersistentVolume.
* The reclaim policy.
* Whether the underlying storage will be deleted.

# 🗁 PVC Binding Modes

Storage provisioning can be affected by the StorageClass volume binding mode.

Two common modes are:

**Immediate**

```yaml
volumeBindingMode: Immediate
```

The volume is provisioned or bound as soon as the PVC is created.

**WaitForFirstConsumer**

```yaml
volumeBindingMode: WaitForFirstConsumer
```

Provisioning or binding is delayed until a Pod using the claim is scheduled.

This allows Kubernetes to consider Pod scheduling constraints and storage topology together.

`WaitForFirstConsumer` is especially useful for topology-constrained storage, including many local and zonal storage systems.

# 🗁 Inspecting PersistentVolumeClaims

List claims in the current namespace:

```bash
kubectl get pvc
```

List claims across all namespaces:

```bash
kubectl get pvc -A
```

Inspect a specific claim:

```bash
kubectl describe pvc application-pvc
```

Display claim YAML:

```bash
kubectl get pvc application-pvc -o yaml
```

Check the bound volume:

```bash
kubectl get pvc application-pvc \
  -o jsonpath='{.spec.volumeName}'
```

Check claim capacity:

```bash
kubectl get pvc application-pvc \
  -o jsonpath='{.status.capacity.storage}'
```

Inspect related PersistentVolumes:

```bash
kubectl get pv
```

# 🗁 PVC Troubleshooting

PersistentVolumeClaims may remain pending or fail to mount for several reasons.

**1. Check claim status**

```bash
kubectl get pvc
```

Look for `Pending`, `Lost`, or other unexpected states.

**2. Describe the claim**

```bash
kubectl describe pvc application-pvc
```

Review events and binding messages.

**3. Check available PersistentVolumes**

```bash
kubectl get pv
```

Confirm that a suitable volume exists when using static provisioning.

**4. Verify requested capacity**

Ensure that the volume has enough advertised capacity.

**5. Verify access modes**

Confirm that the PersistentVolume supports the requested access modes.

**6. Verify StorageClass**

```bash
kubectl get storageclass
```

Ensure that the requested StorageClass exists and has a functioning provisioner when dynamic provisioning is required.

**7. Inspect Pod events**

```bash
kubectl describe pod POD_NAME
```

Look for mount, attachment, and scheduling failures.

**8. Check CSI components**

```bash
kubectl get pods -A
```

Inspect storage controller and node-plugin Pods.

**9. Verify volume topology**

For local or zonal storage, confirm that the Pod can be scheduled on a compatible node.

**10. Review provisioning events**

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

These checks help identify storage matching, provisioning, attachment, and mounting problems.

# 🗁 Common PVC Problems

| Problem | Possible Cause |
|---|---|
| PVC remains Pending | No suitable PV or failed provisioning |
| PVC cannot bind | Access mode or capacity mismatch |
| PVC uses wrong StorageClass | Default class or configuration mismatch |
| Pod remains Pending | Volume binding or scheduling constraints |
| Pod cannot mount volume | CSI or node mount failure |
| PVC enters Lost state | Associated volume is unavailable |
| Expansion fails | Storage driver does not support expansion |
| Data disappears after claim deletion | Reclaim policy deletes underlying storage |
| Multiple Pods cannot mount volume | Unsupported access mode or backend limitation |

# 🗁 PersistentVolumeClaim Best Practices

* Create PVCs for application storage instead of directly depending on storage infrastructure.
* Use StorageClasses to standardize dynamic provisioning.
* Select access modes based on actual storage backend capabilities.
* Use explicit storage requests appropriate to application requirements.
* Understand the default StorageClass behavior.
* Prefer `WaitForFirstConsumer` for suitable topology-aware storage systems.
* Verify reclaim policies before deleting claims.
* Monitor PVC capacity and expansion status.
* Use snapshots and backups for recovery workflows.
* Test restoration instead of relying only on backup creation.
* Avoid assuming that access modes provide application-level locking.
* Document storage dependencies for stateful applications.

# 🗁 Key Takeaways

* A PersistentVolumeClaim is a namespaced request for persistent storage.
* PVCs separate application storage requirements from storage infrastructure.
* Kubernetes binds claims to compatible PersistentVolumes.
* Dynamic provisioning creates storage automatically through a StorageClass.
* PVCs can specify capacity, access modes, volume modes, and storage classes.
* Pods consume persistent storage by referencing PVCs.
* PVCs normally remain available when individual Pods are deleted.
* Storage expansion, cloning, and snapshots depend on infrastructure support.
* Reclaim policies determine what happens to storage after a claim is released.
* Correct PVC management is essential for reliable stateful Kubernetes workloads.
