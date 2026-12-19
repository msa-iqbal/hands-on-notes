# Virtual Machine Storage

Virtual machine storage is the persistent storage layer used by virtual machines to store operating systems, applications, configuration files, and user data.

A hypervisor provides virtual storage devices to virtual machines while managing how those devices map to physical storage resources.

Understanding virtual machine storage is essential for designing reliable virtualization environments, managing disk capacity, improving performance, and protecting data.

# 🗁 Virtual Disk Basics

A virtual disk is a storage device presented to a virtual machine by its hypervisor.

The guest operating system detects it as a normal disk, even though its data may be stored inside a file, a logical volume, or a remote storage system.

### 🖆 How Virtual Disks Work

A virtual disk creates an abstraction between the guest operating system and physical storage.

The storage path typically follows this structure:

```text
Virtual Machine
      |
      v
Guest Operating System
      |
      v
Virtual Disk Controller
      |
      v
Hypervisor Storage Layer
      |
      v
Virtual Disk Backend
      |
      v
Physical or Network Storage
```

The guest operating system performs ordinary disk operations. The hypervisor translates these operations into requests handled by the underlying storage backend.

### 🖆 Virtual Disk Components

| Component | Description |
|---|---|
| Virtual disk | Storage device presented to the guest |
| Disk controller | Interface connecting the virtual disk to the VM |
| Disk image | File representing virtual disk contents |
| Storage backend | Physical, logical, or network storage |
| Cache | Temporary storage used to improve I/O performance |
| Snapshot | Point-in-time representation of disk state |

### 🖆 Virtual Disk Capacity

Virtual disks can be configured with different capacities.

For example:

```text
Virtual Disk Capacity: 100 GB

Guest OS:
  Disk: /dev/sda
  Capacity: 100 GB

Host Storage:
  Virtual disk file: vm-disk.qcow2
  Allocated space: 35 GB
  Maximum virtual capacity: 100 GB
```

The guest sees a 100 GB disk, but the host may initially allocate less physical storage depending on the disk format and allocation strategy.

# 🗁 Virtual Disk Formats

Hypervisors support different virtual disk formats. Each format has different characteristics related to compatibility, performance, snapshots, and storage efficiency.

### 🖆 RAW

RAW is a simple disk image format that stores disk contents without additional image-format metadata.

Characteristics:

* Simple storage representation.
* Low processing overhead.
* Broad compatibility.
* Can use large amounts of physical storage when fully allocated.
* Supports sparse allocation when stored on compatible filesystems.

Example:

```bash
qemu-img create -f raw disk.raw 20G
```

Inspect the image:

```bash
qemu-img info disk.raw
```

### 🖆 QCOW2

QCOW2 is a QEMU Copy-on-Write disk image format.

It supports several useful features:

* Thin provisioning.
* Snapshots.
* Compression.
* Backing files.
* Copy-on-write allocation.

Create a QCOW2 image:

```bash
qemu-img create -f qcow2 disk.qcow2 20G
```

Inspect it:

```bash
qemu-img info disk.qcow2
```

QCOW2 is commonly used with QEMU and KVM environments.

### 🖆 VDI

VDI is the native virtual disk format associated with Oracle VirtualBox.

Create a dynamically allocated VDI disk:

```bash
VBoxManage createmedium disk \
  --filename disk.vdi \
  --size 20480 \
  --format VDI \
  --variant Standard
```

### 🖆 VMDK

VMDK is a virtual disk format commonly associated with VMware products.

It supports different allocation and storage configurations.

Example conversion:

```bash
qemu-img convert \
  -f qcow2 \
  -O vmdk \
  disk.qcow2 \
  disk.vmdk
```

### 🖆 VHD and VHDX

VHD and VHDX are virtual disk formats used by Microsoft virtualization technologies.

VHDX is the newer format and supports larger virtual disks and improved resilience compared with the original VHD format.

Create a VHDX disk using PowerShell:

```powershell
New-VHD `
  -Path "C:\VMs\disk.vhdx" `
  -SizeBytes 40GB `
  -Dynamic
```

# 🗁 Disk Allocation Methods

Virtual disks can allocate physical storage in different ways.

### 🖆 Thick Provisioning

Thick provisioning allocates the configured storage capacity in advance.

Example:

```text
Virtual Disk Capacity: 100 GB
Physical Storage Allocated: 100 GB
```

Advantages:

* Predictable storage allocation.
* Reduced risk of overcommitting storage capacity.
* Potentially more consistent storage behavior.

Disadvantages:

* Consumes physical storage immediately.
* Can waste unused capacity.
* Requires more initial storage space.

### 🖆 Thin Provisioning

Thin provisioning allocates physical storage as the guest writes data.

Example:

```text
Virtual Disk Capacity: 100 GB
Actual Data Written: 25 GB
Physical Storage Used: Approximately 25 GB
```

Advantages:

* Efficient storage utilization.
* Faster initial disk creation.
* Supports flexible capacity planning.

Disadvantages:

* Physical storage can become exhausted.
* Requires monitoring of actual storage consumption.
* May introduce allocation overhead.

### 🖆 Thick vs Thin Provisioning

| Feature | Thick | Thin |
|---|---|---|
| Initial allocation | Full capacity | Small or minimal |
| Storage efficiency | Lower | Higher |
| Capacity predictability | Higher | Depends on available space |
| Overcommitment risk | Lower | Higher |
| Monitoring requirements | Moderate | High |

# 🗁 Virtual Disk Controllers

A virtual disk controller provides the interface through which a guest operating system communicates with virtual disks.

The controller type can affect performance, compatibility, and available device features.

### 🖆 IDE Controller

IDE is an older storage interface.

Characteristics:

* Broad compatibility with older operating systems.
* Limited performance compared with modern interfaces.
* Generally unsuitable for high-performance workloads.

### 🖆 SATA Controller

SATA emulates a common storage interface.

Characteristics:

* Supported by most modern operating systems.
* Easy to configure.
* Suitable for general-purpose virtual machines.
* May introduce additional emulation overhead.

### 🖆 SCSI Controller

SCSI-based virtual controllers are commonly used in server virtualization.

Characteristics:

* Supports multiple virtual disks.
* Suitable for enterprise workloads.
* Supports advanced storage features depending on the implementation.
* Commonly used with VMware and other hypervisors.

### 🖆 VirtIO Controller

VirtIO provides paravirtualized devices designed for virtualization environments.

VirtIO storage drivers reduce the need for traditional hardware emulation and can improve disk I/O performance.

Common Linux device names include:

```text
/dev/vda
/dev/vdb
/dev/vdc
```

Install or enable the appropriate VirtIO drivers when required by the guest operating system.

### 🖆 NVMe Controller

NVMe is a storage interface designed for high-performance non-volatile memory devices.

Virtual NVMe controllers can expose an NVMe device to a guest operating system.

Common guest device names include:

```text
/dev/nvme0n1
/dev/nvme1n1
```

Use NVMe when the hypervisor and guest operating system support it and the workload benefits from the interface.

# 🗁 Storage Backends

A storage backend determines where virtual disk data is physically stored.

### 🖆 Local Storage

Local storage uses disks directly attached to the hypervisor host.

Examples:

* HDD.
* SATA SSD.
* NVMe SSD.
* RAID arrays.
* Local logical volumes.

Advantages:

* Simple architecture.
* Low network dependency.
* Potentially low storage latency.

Limitations:

* Storage may be unavailable if the host fails.
* VM migration between hosts may require disk copying.
* Capacity is limited by the host's storage resources.

### 🖆 Network-Attached Storage

Network storage allows hypervisors to access storage resources over a network.

Common technologies include:

* NFS.
* iSCSI.
* Fibre Channel.
* SMB-based storage in supported environments.

Network storage can provide shared access to virtual machine disks across multiple hypervisor hosts.

### 🖆 Distributed Storage

Distributed storage combines multiple storage devices or nodes into a shared storage system.

Examples include:

* Ceph.
* GlusterFS.
* VMware vSAN.

Distributed storage can provide replication, redundancy, and scalability depending on its configuration.

### 🖆 Storage Architecture Comparison

| Storage Type | Access Method | Common Use |
|---|---|---|
| Local storage | Direct device access | Standalone virtualization |
| NFS | File-based network access | Shared VM storage |
| iSCSI | Block-based network access | Shared block storage |
| Fibre Channel | Dedicated storage fabric | Enterprise storage |
| Distributed storage | Cluster-based access | Highly available virtualization |

# 🗁 Virtual Disk Snapshots

A snapshot captures a point-in-time representation of a virtual machine's disk state.

Snapshots are useful before:

* Operating system upgrades.
* Application deployments.
* Configuration changes.
* Software testing.
* Troubleshooting risky modifications.

### 🖆 How Snapshots Work

Many snapshot implementations use copy-on-write mechanisms.

Instead of immediately duplicating the entire virtual disk, the hypervisor preserves the original data and records subsequent changes separately.

```text
Original Disk
     |
     v
Snapshot Created
     |
     +------------------+
     |                  |
     v                  v
Original Data       New Changes
     |                  |
     +--------+---------+
              |
              v
       Combined Disk View
```

The exact implementation depends on the hypervisor and storage backend.

### 🖆 Snapshot Operations

Typical snapshot operations include:

| Operation | Purpose |
|---|---|
| Create | Capture the current disk state |
| Revert | Return to a previous snapshot state |
| Delete | Remove a snapshot |
| Merge | Integrate snapshot changes into another disk layer |
| Clone | Create another disk or VM from a snapshot state |

### 🖆 Snapshot Limitations

Snapshots are not substitutes for independent backups.

Important considerations:

* Snapshots may consume additional storage.
* Long snapshot chains can complicate disk management.
* Snapshot performance can degrade as chains grow.
* A snapshot stored on the same failed storage system may be lost with the original disk.
* Application consistency may require guest filesystem or application coordination.

Remove unnecessary snapshots according to the hypervisor's recommended procedure.

# 🗁 Disk Image Management with QEMU

QEMU provides the `qemu-img` utility for creating, inspecting, converting, and managing virtual disk images.

### 🖆 Create Virtual Disks

Create a QCOW2 disk:

```bash
qemu-img create -f qcow2 server.qcow2 40G
```

Create a RAW disk:

```bash
qemu-img create -f raw server.raw 40G
```

### 🖆 Inspect Disk Images

Display image information:

```bash
qemu-img info server.qcow2
```

Display detailed information:

```bash
qemu-img info --output=json server.qcow2
```

### 🖆 Convert Disk Formats

Convert QCOW2 to RAW:

```bash
qemu-img convert \
  -f qcow2 \
  -O raw \
  server.qcow2 \
  server.raw
```

Convert RAW to QCOW2:

```bash
qemu-img convert \
  -f raw \
  -O qcow2 \
  server.raw \
  server.qcow2
```

### 🖆 Resize Virtual Disks

Increase virtual disk capacity:

```bash
qemu-img resize server.qcow2 +20G
```

Set the virtual disk capacity explicitly:

```bash
qemu-img resize server.qcow2 80G
```

After resizing, the guest operating system may also need partition and filesystem expansion.

### 🖆 Check Disk Image Consistency

Check a supported disk image:

```bash
qemu-img check server.qcow2
```

Use image checking only when appropriate for the image format and storage state. Avoid modifying an image while another process or running VM is actively using it unless the operation is explicitly supported.

# 🗁 Linux Virtual Machine Disk Management

Linux guests use standard disk-management tools to inspect and manage virtual disks.

### 🖆 List Block Devices

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Display disk usage:

```bash
df -h
```

### 🖆 Inspect Disk Information

```bash
sudo fdisk -l
```

Display detailed block-device information:

```bash
sudo blockdev --getsize64 /dev/vda
```

### 🖆 Expand a Partition

For supported partition layouts, `growpart` can expand a partition into available disk space.

Example:

```bash
sudo growpart /dev/vda 1
```

The example targets partition 1 on `/dev/vda`. Confirm the actual device and partition number before executing it.

### 🖆 Expand a Filesystem

For an ext4 filesystem:

```bash
sudo resize2fs /dev/vda1
```

For an XFS filesystem, run the resize operation against its mounted filesystem:

```bash
sudo xfs_growfs /
```

Partition expansion and filesystem expansion are separate operations. Their exact sequence depends on the guest's partition layout, filesystem, and storage configuration.

# 🗁 Virtual Machine Storage Performance

Virtual disk performance depends on multiple layers, including the guest operating system, virtual controller, hypervisor, storage backend, and physical devices.

### 🖆 Important Performance Metrics

| Metric | Description |
|---|---|
| IOPS | Number of input/output operations per second |
| Throughput | Amount of data transferred per second |
| Latency | Time required to complete an I/O operation |
| Queue depth | Number of outstanding storage requests |
| Read performance | Speed of reading data |
| Write performance | Speed of writing data |

### 🖆 Common Performance Bottlenecks

* Slow physical disks.
* High storage latency.
* Excessive virtual disk snapshots.
* Inefficient disk controllers.
* Insufficient storage IOPS.
* Network congestion in shared storage.
* Host resource contention.
* Incorrect cache configuration.

### 🖆 Monitor Linux Disk Performance

Use `iostat`:

```bash
iostat -xz 1
```

Install the required package on Debian-based systems:

```bash
sudo apt install sysstat
```

Monitor disk activity with `iotop`:

```bash
sudo iotop
```

Check disk utilization:

```bash
lsblk
df -h
```

### 🖆 Benchmark Disk Performance

Use `fio` for controlled storage benchmarking.

Example sequential write test:

```bash
fio \
  --name=sequential-write \
  --filename=/tmp/fio-test.img \
  --size=1G \
  --rw=write \
  --bs=1M \
  --direct=1 \
  --iodepth=16 \
  --numjobs=1 \
  --runtime=30 \
  --time_based \
  --group_reporting
```

The benchmark writes a temporary test file. Select an appropriate test location and size for the environment.

# 🗁 Virtual Disk Backup and Recovery

Virtual disk protection requires a backup strategy that accounts for both VM configuration and disk data.

### 🖆 Backup Approaches

| Method | Description |
|---|---|
| Full backup | Copies all selected VM data |
| Incremental backup | Copies changes since the previous backup |
| Differential backup | Copies changes since the last full backup |
| Image-level backup | Captures virtual disk images |
| Guest-level backup | Uses backup software inside the guest OS |
| Storage replication | Maintains another copy on separate storage |

### 🖆 Backup Considerations

A reliable backup process should account for:

* VM configuration.
* Virtual disk contents.
* Application consistency.
* Database consistency.
* Backup retention.
* Off-host or off-site storage.
* Encryption.
* Recovery time objectives.
* Recovery point objectives.

### 🖆 Restore Testing

A successful backup operation does not prove that recovery will work.

Regularly test:

* Virtual machine restoration.
* Individual file restoration.
* Application startup.
* Database integrity.
* Network connectivity.
* Recovery time.

Keep backup copies independent of the primary virtualization storage system.

# 🗁 Storage Troubleshooting

Virtual machine storage problems can occur at the guest, hypervisor, or physical storage layer.

### 🖆 Virtual Disk Not Detected

Possible causes:

* Virtual disk is not attached.
* Incorrect virtual controller configuration.
* Missing guest storage drivers.
* Unsupported controller type.
* Hypervisor configuration errors.

Useful Linux commands:

```bash
lsblk
sudo fdisk -l
dmesg | grep -i -E 'disk|scsi|virtio|nvme'
```

### 🖆 Insufficient Storage Space

Check guest filesystem capacity:

```bash
df -h
```

Check host storage capacity:

```bash
df -h
```

Inspect large files:

```bash
sudo du -sh /var/lib/libvirt/images/*
```

Possible solutions:

* Expand the virtual disk.
* Remove unnecessary files.
* Clean up unused disk images.
* Consolidate or remove obsolete snapshots.
* Increase physical storage capacity.

### 🖆 Slow Virtual Disk Performance

Investigate:

* Physical disk health.
* Host I/O utilization.
* Guest I/O utilization.
* Storage network latency.
* Snapshot chain depth.
* Virtual controller configuration.
* Storage backend performance.

Useful commands:

```bash
iostat -xz 1
```

```bash
sudo iotop
```

```bash
dmesg | grep -i -E 'error|timeout|reset'
```

### 🖆 Virtual Disk Read-Only

Possible causes:

* Filesystem errors.
* Storage backend failures.
* Incorrect disk permissions.
* Hypervisor protection mechanisms.
* Underlying storage becoming unavailable.

Inspect the guest kernel log:

```bash
dmesg | tail -50
```

Inspect disk mount options:

```bash
findmnt
```

Resolve the underlying issue before attempting to remount or modify the filesystem.

# 🗁 Practical Labs

### 🖆 Lab: Create and Inspect a QCOW2 Disk

Objective: Create a virtual disk and inspect its allocation characteristics.

Tasks:

* Create a 20 GB QCOW2 image.
* Inspect its metadata.
* Compare virtual capacity with actual disk usage.
* Record the disk format and allocation information.

Commands:

```bash
qemu-img create -f qcow2 lab-disk.qcow2 20G

qemu-img info lab-disk.qcow2

du -h lab-disk.qcow2
```

### 🖆 Lab: Convert a Virtual Disk

Objective: Convert a QCOW2 image into RAW format.

```bash
qemu-img convert \
  -f qcow2 \
  -O raw \
  lab-disk.qcow2 \
  lab-disk.raw
```

Inspect both images:

```bash
qemu-img info lab-disk.qcow2

qemu-img info lab-disk.raw
```

Compare their reported virtual sizes and actual host storage usage.

### 🖆 Lab: Resize a Virtual Disk

Objective: Increase the capacity of a virtual disk.

```bash
qemu-img resize lab-disk.qcow2 +10G
```

Verify the new capacity:

```bash
qemu-img info lab-disk.qcow2
```

For a complete VM exercise, attach the disk to a test guest, inspect its block-device layout, and expand its partition and filesystem using the appropriate guest tools.

### 🖆 Lab: Monitor Virtual Disk Activity

Objective: Observe storage I/O inside a Linux virtual machine.

Install monitoring tools:

```bash
sudo apt install sysstat iotop
```

Run:

```bash
iostat -xz 1
```

In another terminal:

```bash
sudo iotop
```

Observe read operations, write operations, utilization, and latency while generating controlled disk activity.

# 🗁 Best Practices

* Choose disk formats based on hypervisor compatibility and workload requirements.
* Use VirtIO or other appropriate paravirtualized controllers when supported.
* Monitor thin-provisioned storage carefully.
* Avoid maintaining unnecessary snapshot chains.
* Keep independent backups.
* Test restoration procedures regularly.
* Monitor storage latency, IOPS, and throughput.
* Use reliable storage devices and appropriate redundancy.
* Separate critical VM storage workloads when resource contention becomes significant.
* Document virtual disk capacity, allocation type, controller, and storage location.
* Expand guest partitions and filesystems carefully after increasing virtual disk capacity.
* Never assume that a snapshot is equivalent to a backup.

# 🗁 Summary

Virtual machine storage provides persistent disk resources to guest operating systems through a hypervisor abstraction layer.

Important concepts include:

* Virtual disk formats such as RAW, QCOW2, VDI, and VMDK.
* Thick and thin provisioning.
* Virtual storage controllers such as SATA, SCSI, VirtIO, and NVMe.
* Local, network, and distributed storage backends.
* Snapshot management.
* Disk image creation, conversion, inspection, and resizing.
* Storage monitoring, benchmarking, backup, and recovery.

A well-designed virtual storage architecture balances performance, capacity, reliability, compatibility, and recoverability.
