# Kubernetes StorageClasses

A StorageClass is a Kubernetes resource that defines how persistent storage should be dynamically provisioned.

It allows cluster administrators to describe different storage configurations and make them available to applications through PersistentVolumeClaims (PVCs).

Instead of manually creating PersistentVolumes for every application, administrators can configure StorageClasses backed by storage provisioners.

Applications then request storage by specifying a StorageClass in their PVC.

StorageClasses are especially important in cloud environments, container platforms, and clusters using Container Storage Interface (CSI) drivers.

# 🗁 What Is a StorageClass?

A StorageClass is a cluster-scoped Kubernetes resource that describes a class of storage.

Different StorageClasses can represent different storage characteristics, such as:

* Performance levels.
* Storage types.
* Replication configurations.
* Disk types.
* Availability zones.
* Provisioning policies.
* Filesystem options.

For example, a cluster might provide:

| StorageClass | Intended Use |
|---|---|
| `standard` | General application storage |
| `fast-storage` | High-performance workloads |
| `slow-storage` | Low-cost archival workloads |
| `shared-storage` | Shared filesystem workloads |
| `encrypted-storage` | Storage with encryption requirements |

The actual behavior depends on the configured provisioner and its supported parameters.

# 🗁 Why StorageClasses Are Needed

Without StorageClasses, administrators often need to provision PersistentVolumes manually.

This creates additional operational work when applications frequently request storage.

StorageClasses provide several advantages:

* Automate persistent storage provisioning.
* Standardize storage configurations.
* Support multiple storage tiers.
* Reduce manual PersistentVolume management.
* Separate application storage requests from infrastructure details.
* Integrate with cloud storage providers and CSI drivers.
* Support topology-aware volume provisioning.

For example, a database application can request `fast-storage`, while a development application requests `standard`.

Both applications use PVCs without needing to understand the underlying storage implementation.

# 🗁 StorageClass Architecture

A StorageClass connects PVC requests to a storage provisioner.

```mermaid
flowchart TD
    A["Application Pod"] --> B["PersistentVolumeClaim"]
    B --> C["StorageClass"]
    C --> D["Storage Provisioner"]
    D --> E["Storage Backend"]
    E --> F["PersistentVolume"]
    F --> G["PVC Bound"]
    G --> A
```

The main components are:

| Component | Responsibility |
|---|---|
| PVC | Requests storage |
| StorageClass | Defines provisioning configuration |
| Provisioner | Creates storage |
| Storage Backend | Provides actual storage |
| PV | Represents provisioned storage |
| Pod | Consumes storage |

# 🗁 StorageClass YAML Structure

A StorageClass uses the `storage.k8s.io/v1` API.

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-storage

provisioner: example.com/csi-driver

parameters:
  type: fast
  encrypted: "true"

reclaimPolicy: Delete

volumeBindingMode: WaitForFirstConsumer

allowVolumeExpansion: true
```

Important fields:

| Field | Description |
|---|---|
| `provisioner` | Identifies the storage provisioner |
| `parameters` | Supplies provisioner-specific configuration |
| `reclaimPolicy` | Determines what happens after a volume is released |
| `volumeBindingMode` | Controls when volume binding and provisioning occur |
| `allowVolumeExpansion` | Enables supported volume expansion |
| `mountOptions` | Specifies supported filesystem mount options |
| `allowedTopologies` | Restricts provisioning to selected topology segments |

The provisioner and parameters must match the capabilities of the installed storage driver.

The example uses a placeholder provisioner and is not directly usable without a matching driver.

# 🗁 Storage Provisioners

A provisioner is responsible for creating storage when a PVC requests it.

Kubernetes supports different provisioning implementations.

Examples include:

* CSI storage drivers.
* Cloud provider storage integrations.
* Network storage systems.
* Distributed storage platforms.
* Local storage provisioners.

Common storage technologies include:

| Technology | Storage Type |
|---|---|
| Amazon EBS CSI | Cloud block storage |
| Azure Disk CSI | Cloud block storage |
| Google Compute Engine Persistent Disk CSI | Cloud block storage |
| NFS CSI | Network filesystem |
| Ceph CSI | Distributed storage |
| Longhorn | Distributed block storage |

The provisioner determines which parameters and storage features are available.

# 🗁 Creating a StorageClass

To create a StorageClass, define its provisioner and configuration.

Example using a placeholder CSI driver:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: application-storage

provisioner: example.com/csi-driver

parameters:
  type: standard

reclaimPolicy: Delete

volumeBindingMode: WaitForFirstConsumer

allowVolumeExpansion: true
```

Save the configuration as `storage-class.yaml`.

Create the resource:

```bash
kubectl apply -f storage-class.yaml
```

Verify it:

```bash
kubectl get storageclass
```

Inspect its configuration:

```bash
kubectl describe storageclass application-storage
```

# 🗁 Using a StorageClass in a PVC

A PVC requests a StorageClass through `storageClassName`.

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
      storage: 10Gi

  storageClassName: application-storage
```

Create the claim:

```bash
kubectl apply -f application-pvc.yaml
```

Kubernetes identifies the requested StorageClass and invokes its provisioner when dynamic provisioning is supported.

Inspect the claim:

```bash
kubectl get pvc
```

Inspect the provisioned volume:

```bash
kubectl get pv
```

The claim should become `Bound` when provisioning and binding succeed.

# 🗁 Default StorageClass

A cluster can designate one StorageClass as its default.

When a PVC does not specify `storageClassName`, Kubernetes can use the default StorageClass.

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard

  annotations:
    storageclass.kubernetes.io/is-default-class: "true"

provisioner: example.com/csi-driver
```

Inspect StorageClasses:

```bash
kubectl get storageclass
```

Example output:

```text
NAME                 PROVISIONER              DEFAULT
standard             example.com/csi-driver   Yes
fast-storage         example.com/csi-driver   No
```

A PVC without an explicit StorageClass can use the default:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: default-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi
```

Important distinction:

* Omitting `storageClassName` allows default StorageClass assignment.
* Setting `storageClassName: ""` explicitly requests no StorageClass.

A cluster should normally have one intended default StorageClass. If multiple classes are marked as default, Kubernetes uses the most recently created default when assigning a default to new claims.

# 🗁 Changing the Default StorageClass

A StorageClass can be marked as non-default by changing its annotation.

Remove the default annotation:

```bash
kubectl patch storageclass standard \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
```

Mark another class as default:

```bash
kubectl patch storageclass fast-storage \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

Verify the result:

```bash
kubectl get storageclass
```

Changing the default StorageClass does not automatically migrate existing PVCs or their data.

# 🗁 Reclaim Policies

A StorageClass can define the reclaim policy for dynamically provisioned PersistentVolumes.

Two commonly used policies are:

**Delete**

```yaml
reclaimPolicy: Delete
```

When the PVC is deleted and the PV is released, Kubernetes and the provisioner attempt to delete the associated storage asset.

This is useful for temporary or automatically managed storage.

**Retain**

```yaml
reclaimPolicy: Retain
```

The underlying storage is retained after the claim is released.

Administrators must manage the released volume and its data manually.

This is useful when preserving data is important.

| Policy | Behavior | Typical Use |
|---|---|---|
| `Delete` | Deletes provisioned storage when supported | Disposable application storage |
| `Retain` | Preserves storage for manual recovery | Important or manually managed data |

The StorageClass reclaim policy is applied to dynamically provisioned PersistentVolumes. Changing the StorageClass later does not automatically change the reclaim policy of existing PVs.

# 🗁 Volume Binding Modes

The `volumeBindingMode` field controls when a volume is provisioned or bound.

Kubernetes supports two primary modes.

**Immediate**

```yaml
volumeBindingMode: Immediate
```

Provisioning or binding begins as soon as the PVC is created.

This mode is appropriate when storage can be provisioned independently of Pod scheduling.

**WaitForFirstConsumer**

```yaml
volumeBindingMode: WaitForFirstConsumer
```

Provisioning or binding is delayed until a Pod using the PVC is scheduled.

Kubernetes can then consider:

* Node availability.
* Pod scheduling constraints.
* Storage topology.
* Availability zones.
* Node affinity.
* Resource requirements.

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: topology-aware-storage

provisioner: example.com/csi-driver

volumeBindingMode: WaitForFirstConsumer
```

This mode is particularly useful for local storage and topology-constrained cloud disks.

# 🗁 Allowing Volume Expansion

The `allowVolumeExpansion` field determines whether PVC capacity expansion is permitted through a StorageClass.

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: expandable-storage

provisioner: example.com/csi-driver

allowVolumeExpansion: true
```

A PVC using this class can request a larger capacity when the storage driver supports expansion.

For example:

```yaml
resources:
  requests:
    storage: 10Gi
```

Can be updated to:

```yaml
resources:
  requests:
    storage: 30Gi
```

The provisioner and filesystem must support the requested expansion.

Kubernetes does not support shrinking a PVC through normal volume expansion.

# 🗁 StorageClass Parameters

The `parameters` field passes configuration to the storage provisioner.

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: premium-storage

provisioner: example.com/csi-driver

parameters:
  type: premium
  encrypted: "true"
  replication: "3"
```

Parameters are provisioner-specific.

One driver might use `type` to select a disk tier, while another uses a different parameter name.

Always consult the documentation for the installed CSI driver before configuring parameters.

# 🗁 Mount Options

StorageClasses can define mount options for supported storage systems.

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-storage

provisioner: example.com/nfs-csi-driver

mountOptions:
  - hard
  - nfsvers=4.1
```

Mount options are passed to the storage system when supported.

Kubernetes does not validate whether every mount option is valid for the selected filesystem or driver.

An invalid option can cause volume mounting to fail.

# 🗁 Allowed Topologies

Some storage systems restrict volumes to specific zones, regions, or node groups.

The `allowedTopologies` field restricts where volumes can be provisioned.

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: regional-storage

provisioner: example.com/csi-driver

allowedTopologies:
  - matchLabelExpressions:
      - key: topology.kubernetes.io/zone
        values:
          - zone-a
          - zone-b
```

This restricts provisioning to the specified topology values supported by the driver.

Topology configuration is important for workloads using zonal disks and other location-dependent storage.

# 🗁 StorageClass with a Cloud Storage Driver

A cloud storage provider typically supplies its own CSI driver and supported parameters.

For example, an Amazon EBS StorageClass can use the EBS CSI provisioner.

Illustrative configuration:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3-storage

provisioner: ebs.csi.aws.com

parameters:
  type: gp3
  encrypted: "true"

reclaimPolicy: Delete

volumeBindingMode: WaitForFirstConsumer

allowVolumeExpansion: true
```

This configuration assumes that:

* The Amazon EBS CSI driver is installed.
* The cluster has appropriate cloud permissions.
* The provisioner supports the selected parameters.
* The cluster is configured for compatible topology and networking.

Create it:

```bash
kubectl apply -f gp3-storage.yaml
```

Create a PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: cloud-disk-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 20Gi

  storageClassName: gp3-storage
```

Kubernetes can provision an EBS volume when the PVC is consumed and the storage requirements are satisfied.

# 🗁 Local Storage StorageClass

Local storage uses disks physically attached to individual cluster nodes.

A local storage provisioner can dynamically manage local PersistentVolumes.

A StorageClass for a local static provisioner might look like this:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-storage

provisioner: kubernetes.io/no-provisioner

volumeBindingMode: WaitForFirstConsumer
```

The `kubernetes.io/no-provisioner` provisioner does not dynamically create local volumes.

It is used with manually created local PersistentVolumes and delayed binding.

Example local PV:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv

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
                - worker-node-1
```

The node affinity ensures that Kubernetes schedules workloads using this volume on a compatible node.

Local storage is useful for workloads that benefit from node-local performance, but it introduces node availability and data recovery considerations.

# 🗁 StorageClass and CSI Drivers

The Container Storage Interface (CSI) is a standard interface that allows storage systems to integrate with container orchestration platforms.

Kubernetes uses CSI drivers to communicate with external storage systems.

A CSI driver commonly provides components such as:

* Controller plugin.
* Node plugin.
* Volume provisioning.
* Volume attachment.
* Volume mounting.
* Volume expansion.
* Snapshot operations.

A StorageClass identifies the provisioner associated with the driver.

Example:

```yaml
provisioner: ebs.csi.aws.com
```

The provisioner name must match the registered CSI driver.

Inspect registered CSI drivers:

```bash
kubectl get csidrivers
```

Inspect CSI-related Pods:

```bash
kubectl get pods -A
```

StorageClass configuration alone does not install or configure a CSI driver.

# 🗁 Managing StorageClasses

List all StorageClasses:

```bash
kubectl get storageclass
```

Short form:

```bash
kubectl get sc
```

Inspect a StorageClass:

```bash
kubectl describe storageclass fast-storage
```

Display YAML:

```bash
kubectl get storageclass fast-storage -o yaml
```

Get provisioner information:

```bash
kubectl get storageclass fast-storage \
  -o jsonpath='{.provisioner}'
```

List PVCs using a particular StorageClass:

```bash
kubectl get pvc -A \
  -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,STORAGECLASS:.spec.storageClassName,STATUS:.status.phase'
```

List provisioned PersistentVolumes:

```bash
kubectl get pv
```

# 🗁 Deleting a StorageClass

Delete a StorageClass using:

```bash
kubectl delete storageclass fast-storage
```

Deleting a StorageClass does not automatically delete the PVCs or PersistentVolumes that already use it.

However, existing volumes may depend on the provisioner and its infrastructure for ongoing operations.

Before deleting a StorageClass, inspect its usage:

```bash
kubectl get pvc -A
kubectl get pv
```

Avoid removing a StorageClass while active workloads depend on its storage configuration.

# 🗁 StorageClass Troubleshooting

Storage provisioning can fail for several reasons.

**1. Verify the StorageClass**

```bash
kubectl get storageclass
```

Confirm that the requested class exists.

**2. Inspect the StorageClass**

```bash
kubectl describe storageclass fast-storage
```

Check the provisioner, parameters, and binding mode.

**3. Inspect the PVC**

```bash
kubectl describe pvc application-pvc
```

Review events for provisioning or binding failures.

**4. Check CSI drivers**

```bash
kubectl get csidrivers
```

Confirm that the expected driver is registered.

**5. Inspect CSI Pods**

```bash
kubectl get pods -A
```

Check controller and node-plugin health.

**6. Inspect Kubernetes events**

```bash
kubectl get events -A \
  --sort-by=.metadata.creationTimestamp
```

Look for provisioning, attachment, and scheduling errors.

**7. Check storage permissions**

Verify that the CSI driver has the permissions required to create and manage storage.

**8. Verify topology**

Ensure that the requested storage can be provisioned in a compatible zone or on an eligible node.

**9. Check provisioner parameters**

Confirm that all parameters are supported by the installed driver.

**10. Inspect storage backend health**

Check the cloud provider, storage cluster, or external storage system for capacity and service problems.

# 🗁 Common StorageClass Problems

| Problem | Possible Cause |
|---|---|
| StorageClass not found | Incorrect `storageClassName` |
| PVC remains Pending | Provisioning failure or no matching PV |
| Provisioner not found | Missing or incorrectly installed CSI driver |
| Volume provisioning fails | Invalid parameters or insufficient permissions |
| Pod cannot mount volume | CSI node plugin or mount failure |
| Volume provisioned in wrong zone | Incorrect topology configuration |
| PVC expansion fails | Unsupported expansion capability |
| Default StorageClass not applied | Missing or incorrect default annotation |
| Local volume cannot schedule | Node affinity or topology mismatch |

# 🗁 StorageClass Best Practices

* Define storage classes according to actual workload requirements.
* Use clear and consistent StorageClass names.
* Install and validate the storage provisioner before creating dependent claims.
* Use `WaitForFirstConsumer` for topology-aware storage when appropriate.
* Enable volume expansion only when the provisioner supports it.
* Choose reclaim policies deliberately.
* Use `Retain` for storage that requires manual data preservation.
* Use `Delete` for disposable dynamically provisioned storage.
* Document provisioner-specific parameters.
* Monitor storage capacity and provisioning failures.
* Avoid deleting StorageClasses that active workloads depend on.
* Test backup, restore, and recovery procedures.
* Use appropriate encryption and access controls for sensitive workloads.
* Keep storage driver versions compatible with the Kubernetes environment.

# 🗁 Key Takeaways

* A StorageClass defines how persistent storage is provisioned.
* StorageClasses are cluster-scoped resources.
* PVCs request storage through `storageClassName`.
* Provisioners create storage using compatible storage backends.
* Default StorageClasses simplify storage requests.
* Reclaim policies control the handling of released dynamically provisioned volumes.
* `Immediate` and `WaitForFirstConsumer` control binding and provisioning timing.
* Volume expansion depends on driver and backend support.
* CSI drivers provide integration between Kubernetes and external storage systems.
* StorageClasses make persistent storage provisioning more consistent and automated.
