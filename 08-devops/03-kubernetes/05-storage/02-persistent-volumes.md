# Kubernetes Persistent Volumes

Kubernetes PersistentVolumes (PVs) provide storage resources that exist independently of individual Pods.

Unlike temporary volumes such as `emptyDir`, PersistentVolumes are designed to provide storage that can remain available after a Pod is deleted or replaced.

PersistentVolumes are part of the Kubernetes persistent storage architecture. They allow administrators and storage systems to provide storage resources that applications can consume through PersistentVolumeClaims.

This abstraction separates storage provisioning and management from application deployment.

# 🗁 What Is a PersistentVolume?

A PersistentVolume (PV) is a cluster-level storage resource provisioned by an administrator or dynamically created through a StorageClass.

It represents storage that Kubernetes can make available to workloads.

A PersistentVolume can represent:

* Cloud block storage.
* Network-attached storage.
* Distributed storage.
* Local node storage.
* Storage provided through CSI drivers.
* Other supported storage systems.

Example:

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

This example defines a `10Gi` PersistentVolume backed by a directory on the node.

`hostPath` is suitable for demonstrations and controlled single-node environments, but it is generally not appropriate for production shared storage.

# 🗁 Why PersistentVolumes Are Needed

Applications frequently need data to survive Pod replacement.

Examples include:

* Database files.
* Uploaded documents.
* Application-generated reports.
* Persistent caches.
* Message broker data.
* Search engine indexes.
* Stateful application data.

Without persistent storage, application data may disappear when a Pod is removed.

PersistentVolumes provide a storage abstraction that allows workloads to use storage independently of their Pod lifecycle.

# 🗁 Persistent Storage Architecture

Kubernetes persistent storage commonly involves three resources:

* PersistentVolume (PV).
* PersistentVolumeClaim (PVC).
* StorageClass.

```mermaid
flowchart TD
    A["Application Pod"] --> B["Volume Mount"]
    B --> C["PersistentVolumeClaim"]
    C --> D["PersistentVolume"]
    D --> E["Storage Backend"]
    E --> F["Disk / Network Storage / Cloud Volume"]
    G["StorageClass"] --> H["Dynamic Provisioning"]
    H --> D
```

Their responsibilities are different:

| Resource | Responsibility |
|---|---|
| PersistentVolume | Represents available storage |
| PersistentVolumeClaim | Requests storage |
| StorageClass | Defines storage provisioning behavior |

A Pod normally references a PVC rather than directly selecting a PV.

# 🗁 PersistentVolume Lifecycle

PersistentVolumes have a lifecycle independent of the Pods that consume them.

A typical lifecycle includes:

1. Storage is provisioned.
2. A PersistentVolume becomes available.
3. A PersistentVolumeClaim requests storage.
4. Kubernetes binds the claim to a suitable volume.
5. A Pod references the claim.
6. The storage is mounted into the Pod.
7. The Pod is removed or replaced.
8. The claim and volume follow their respective lifecycle and reclaim policies.

```mermaid
flowchart TD
    A["Storage Provisioning"] --> B["PersistentVolume Created"]
    B --> C["PVC Created"]
    C --> D["PV Bound to PVC"]
    D --> E["Pod Uses PVC"]
    E --> F["Pod Removed"]
    F --> G["PVC Lifecycle Continues"]
    G --> H["Claim Released or Reused"]
```

The storage itself can remain available after a Pod is deleted.

# 🗁 Creating a PersistentVolume

A PersistentVolume can be created manually.

Create `application-pv.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: application-pv

spec:
  capacity:
    storage: 10Gi

  volumeMode: Filesystem

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual

  hostPath:
    path: /mnt/data/application
    type: DirectoryOrCreate
```

Apply the configuration:

```bash
kubectl apply -f application-pv.yaml
```

Inspect PersistentVolumes:

```bash
kubectl get pv
```

Describe a volume:

```bash
kubectl describe pv application-pv
```

The volume should initially appear as `Available` if it has not been bound to a claim.

# 🗁 PersistentVolume Specification

A PersistentVolume contains several important fields.

| Field | Description |
|---|---|
| `capacity` | Declares the available storage capacity |
| `volumeMode` | Defines filesystem or block storage |
| `accessModes` | Declares supported access modes |
| `persistentVolumeReclaimPolicy` | Defines behavior after claim release |
| `storageClassName` | Associates the volume with a StorageClass |
| `mountOptions` | Specifies supported filesystem mount options |
| `nodeAffinity` | Restricts local storage to suitable nodes |
| `csi` | Defines a CSI-backed storage volume |

Not every field is required for every storage backend.

# 🗁 Volume Capacity

The `capacity.storage` field defines the storage capacity advertised by a PersistentVolume.

Example:

```yaml
capacity:
  storage: 20Gi
```

Common Kubernetes storage units include:

| Unit | Meaning |
|---|---|
| `Ki` | Kibibyte |
| `Mi` | Mebibyte |
| `Gi` | Gibibyte |
| `Ti` | Tebibyte |
| `K` | Kilobyte |
| `M` | Megabyte |
| `G` | Gigabyte |
| `T` | Terabyte |

Binary units such as `Gi` are commonly used in Kubernetes storage specifications.

The declared capacity is used for storage matching. It does not guarantee that every storage backend enforces the requested capacity in exactly the same way.

# 🗁 Volume Modes

PersistentVolumes support two volume modes.

**Filesystem**

```yaml
volumeMode: Filesystem
```

This exposes storage as a filesystem that can be mounted into a container directory.

It is the default volume mode.

**Block**

```yaml
volumeMode: Block
```

This exposes storage as a raw block device instead of a mounted filesystem.

Block volumes are useful for applications that manage their own filesystem or require direct block-device access.

Example Pod configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: block-storage-example

spec:
  containers:
    - name: application
      image: busybox:1.36
      command:
        - sh
        - -c
        - "sleep 3600"

      volumeDevices:
        - name: storage
          devicePath: /dev/storage

  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: block-storage-pvc
```

For raw block storage, containers use `volumeDevices` rather than `volumeMounts`.

# 🗁 Access Modes

Access modes describe how a volume can be mounted by workloads.

Kubernetes supports several access modes.

| Access Mode | Description |
|---|---|
| `ReadWriteOnce` | Read-write mounting by a single node |
| `ReadOnlyMany` | Read-only mounting by multiple nodes |
| `ReadWriteMany` | Read-write mounting by multiple nodes |
| `ReadWriteOncePod` | Read-write mounting by a single Pod |

**ReadWriteOnce (RWO)**

```yaml
accessModes:
  - ReadWriteOnce
```

Allows read-write mounting from a single node.

Multiple Pods on that same node may be able to use the volume, depending on the storage implementation and other constraints.

**ReadOnlyMany (ROX)**

```yaml
accessModes:
  - ReadOnlyMany
```

Allows read-only mounting from multiple nodes when supported by the storage backend.

**ReadWriteMany (RWX)**

```yaml
accessModes:
  - ReadWriteMany
```

Allows read-write mounting from multiple nodes when supported by the storage backend.

**ReadWriteOncePod (RWOP)**

```yaml
accessModes:
  - ReadWriteOncePod
```

Restricts read-write mounting to a single Pod across the cluster.

This mode requires compatible CSI support.

Access modes are primarily used for PV/PVC matching and mount constraints. They should not be treated as a general filesystem security mechanism.

# 🗁 PersistentVolume Reclaim Policies

A reclaim policy defines what happens to a PersistentVolume after its claim is released.

Kubernetes supports three reclaim policies.

**Retain**

```yaml
persistentVolumeReclaimPolicy: Retain
```

The volume remains available for manual recovery and management.

The PV generally enters the `Released` phase after its claim is deleted.

Administrators must handle data preservation and reuse.

**Delete**

```yaml
persistentVolumeReclaimPolicy: Delete
```

The underlying storage asset is deleted when the claim is released, if supported by the provisioner.

This is commonly used with dynamically provisioned storage.

**Recycle**

```yaml
persistentVolumeReclaimPolicy: Recycle
```

This is a deprecated policy and is not supported by modern Kubernetes storage workflows.

Use `Retain` or `Delete` according to the required data lifecycle.

# 🗁 PersistentVolume Status

A PersistentVolume can have several phases.

| Phase | Description |
|---|---|
| `Available` | Volume is available for binding |
| `Bound` | Volume is bound to a PVC |
| `Released` | Claim was deleted, but the volume has not been reclaimed |
| `Failed` | Volume failed an automatic reclamation operation |

Inspect volume status:

```bash
kubectl get pv
```

Example:

```text
NAME             CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS
application-pv   10Gi       RWO            Retain           Available
```

# 🗁 Static Provisioning

Static provisioning means administrators create PersistentVolumes before applications request storage.

The workflow is:

1. Administrator prepares storage.
2. Administrator creates a PersistentVolume.
3. Application creates a PersistentVolumeClaim.
4. Kubernetes matches the claim with an available volume.
5. The claim becomes bound.

```mermaid
flowchart TD
    A["Administrator"] --> B["Prepare Storage"]
    B --> C["Create PersistentVolume"]
    D["Application"] --> E["Create PVC"]
    C --> F["Kubernetes Binding"]
    E --> F
    F --> G["Bound PV and PVC"]
    G --> H["Pod Uses Storage"]
```

Static provisioning is useful when storage must be manually controlled or when an environment uses pre-existing storage resources.

# 🗁 PersistentVolume Using Local Storage

Kubernetes supports local PersistentVolumes for storage physically attached to a specific node.

Unlike a generic `hostPath`, a local PersistentVolume includes node affinity.

Example:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-storage-pv

spec:
  capacity:
    storage: 20Gi

  volumeMode: Filesystem

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: local-storage

  local:
    path: /mnt/disks/volume1

  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - worker-01
```

This volume can be used only on the specified node.

Local storage can provide high performance, but it introduces node dependency.

If the node becomes unavailable, the workload may not be able to access its data until that node or storage is recovered.

# 🗁 PersistentVolume Using CSI

The Container Storage Interface (CSI) allows storage vendors to integrate their storage systems with Kubernetes.

A CSI-backed PersistentVolume can be represented using a CSI volume source.

Example structure:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: csi-storage-pv

spec:
  capacity:
    storage: 50Gi

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: example-csi

  csi:
    driver: example.storage.k8s.io
    volumeHandle: storage-volume-001
    fsType: ext4
```

The driver name and volume handle must correspond to a real CSI driver and provisioned storage volume.

CSI enables capabilities such as:

* Dynamic volume provisioning.
* Volume attachment and detachment.
* Volume expansion.
* Snapshot integration.
* Storage-specific management.

The available capabilities depend on the installed CSI driver.

# 🗁 StorageClass Association

A PersistentVolume can be associated with a StorageClass through `storageClassName`.

Example:

```yaml
storageClassName: fast-storage
```

A PVC requesting `fast-storage` can bind to a compatible PV with the same StorageClass.

A special case is:

```yaml
storageClassName: ""
```

This explicitly requests a volume without a StorageClass.

If `storageClassName` is omitted from a PVC, Kubernetes may assign the cluster's default StorageClass.

StorageClass behavior is covered in a later topic.

# 🗁 PersistentVolume Binding

Kubernetes binds a PersistentVolumeClaim to a suitable PersistentVolume.

The matching process considers:

* Requested storage capacity.
* Access modes.
* Volume mode.
* StorageClass.
* Selector requirements.
* Volume availability.
* Topology and node affinity constraints.

For example, a PVC requesting `10Gi` cannot bind to a volume advertising only `5Gi`.

A volume with a matching capacity may still be unsuitable if its access modes or StorageClass do not satisfy the claim.

# 🗁 Reserving a PersistentVolume

A PersistentVolume can be reserved for a specific PVC using `claimRef`.

Example:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: reserved-pv

spec:
  capacity:
    storage: 10Gi

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual

  claimRef:
    namespace: production
    name: database-pvc

  hostPath:
    path: /mnt/data/database
    type: DirectoryOrCreate
```

This reserves the volume for the specified claim.

The claim must still satisfy the volume's matching requirements.

# 🗁 PersistentVolume and Pod Integration

Pods consume persistent storage through PersistentVolumeClaims.

The Pod does not normally reference a PersistentVolume directly.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: database-example

spec:
  containers:
    - name: database
      image: postgres:17

      volumeMounts:
        - name: database-storage
          mountPath: /var/lib/postgresql/data

  volumes:
    - name: database-storage
      persistentVolumeClaim:
        claimName: database-pvc
```

The claim named `database-pvc` must exist in the same namespace as the Pod.

Kubernetes uses the claim to identify the associated PersistentVolume.

# 🗁 Inspecting PersistentVolumes

List all PersistentVolumes:

```bash
kubectl get pv
```

Get detailed information:

```bash
kubectl describe pv application-pv
```

Display YAML:

```bash
kubectl get pv application-pv -o yaml
```

List PersistentVolumes with additional columns:

```bash
kubectl get pv \
  -o custom-columns=NAME:.metadata.name,CAPACITY:.spec.capacity.storage,STATUS:.status.phase,CLASS:.spec.storageClassName
```

Inspect volume status:

```bash
kubectl get pv -o wide
```

These commands help administrators understand volume capacity, binding state, storage class, and reclaim policy.

# 🗁 PersistentVolume Troubleshooting

PersistentVolume problems can prevent applications from starting or accessing their data.

**1. Check PersistentVolume status**

```bash
kubectl get pv
```

Confirm that the expected volume is available or bound.

**2. Inspect the volume**

```bash
kubectl describe pv application-pv
```

Review capacity, access modes, storage class, reclaim policy, and events.

**3. Check PVC binding**

```bash
kubectl get pvc -A
```

A PVC may remain `Pending` if no suitable PV is available or dynamic provisioning cannot complete.

**4. Inspect Pod events**

```bash
kubectl describe pod POD_NAME
```

Look for volume mounting or attachment errors.

**5. Check node affinity**

Local volumes require compatible node placement.

Inspect:

```bash
kubectl get pv application-pv -o yaml
```

**6. Verify storage backend availability**

Check the underlying disk, network storage, or CSI driver.

**7. Inspect CSI components**

```bash
kubectl get pods -A
```

Look for storage controller or node-plugin failures.

**8. Review reclaim policy**

A retained volume may remain in the `Released` phase after its PVC is deleted.

Do not assume that a released volume is immediately reusable.

# 🗁 PersistentVolume Best Practices

* Use PersistentVolumes and PersistentVolumeClaims to separate storage management from application deployment.
* Prefer CSI-backed storage for production environments where appropriate.
* Use `Retain` for storage requiring manual data preservation.
* Use `Delete` when automatic storage cleanup is intended and supported.
* Avoid using `hostPath` for general production application storage.
* Understand the difference between `ReadWriteOnce` and `ReadWriteOncePod`.
* Use local volumes only when node dependency is acceptable.
* Monitor storage capacity and backend health.
* Verify reclaim policies before deleting PVCs.
* Test storage recovery and backup procedures.
* Use StorageClasses for standardized provisioning.
* Protect sensitive data through appropriate storage access controls and encryption.

# 🗁 Key Takeaways

* A PersistentVolume is a cluster-level storage resource.
* PersistentVolumes can be statically or dynamically provisioned.
* PersistentVolumeClaims request storage from available volumes.
* Pods normally consume persistent storage through PVCs.
* Access modes describe supported volume mounting behavior.
* Reclaim policies control what happens after a claim is released.
* Local PersistentVolumes require node affinity.
* CSI provides integration with external storage systems.
* Persistent storage can survive Pod replacement, depending on the underlying storage and its lifecycle.
* Storage capacity, topology, permissions, and recovery must be considered in production environments.
