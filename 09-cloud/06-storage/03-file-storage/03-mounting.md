# Mounting Cloud File Systems

Mounting is the process of making a remote or local file system accessible through a directory in an operating system.

In cloud environments, mounting allows virtual machines, containers, and other compute workloads to access managed file storage through network file protocols such as NFS and SMB.

For example, a Linux virtual machine can mount an NFS file share at:

```text
/mnt/shared
```

After mounting, applications can access remote files using normal file operations:

```bash
ls /mnt/shared
cat /mnt/shared/config.json
cp report.txt /mnt/shared/
```

The application interacts with the mounted directory while the operating system and network file-system client communicate with the remote storage service.

# 🗁 Mounting Architecture

A typical cloud file-system mounting process involves the following components:

* **File storage service:** Provides the remote file system.
* **Network:** Connects the client to the storage service.
* **Protocol:** Defines communication between the client and server.
* **Client utilities:** Provide NFS or SMB mounting functionality.
* **Mount point:** A local directory where the remote file system becomes accessible.
* **Authentication and authorization:** Control access to the remote files.

### 🖆 Architecture Diagram

```mermaid
flowchart TB
    App["Application"]
    Mount["Local Mount Point<br/>/mnt/shared"]
    Client["NFS or SMB Client"]
    Network["Private Network"]
    Service["Cloud File Storage"]
    Data["Remote Files and Directories"]

    App --> Mount
    Mount --> Client
    Client --> Network
    Network --> Service
    Service --> Data
```

# 🗁 Mounting Fundamentals

### 🖆 What Is a Mount Point?

A mount point is an existing directory used to access a mounted file system.

For example:

```bash
sudo mkdir -p /mnt/shared
```

The directory `/mnt/shared` becomes the access location for the remote file system after a successful mount.

Before mounting, it is an ordinary local directory.

After mounting, the remote file-system contents appear through that directory.

### 🖆 Mount Command

Linux uses the `mount` command to attach file systems to the directory hierarchy.

General syntax:

```bash
sudo mount -t TYPE OPTIONS SOURCE TARGET
```

Where:

* `TYPE`: File-system type, such as `nfs`, `nfs4`, or `cifs`.
* `OPTIONS`: Optional protocol and mount configuration.
* `SOURCE`: Remote file-system address and export or share.
* `TARGET`: Local mount-point directory.

Example:

```bash
sudo mount -t nfs \
  10.0.0.10:/shared \
  /mnt/shared
```

### 🖆 Verify Mounted File Systems

Use:

```bash
findmnt
```

Show NFS mounts:

```bash
findmnt -t nfs,nfs4
```

Display disk usage:

```bash
df -hT
```

Display mount information:

```bash
mount
```

These commands help verify that the remote file system is attached and identify its mount options.

# 🗁 Mounting NFS File Systems

NFS is widely used for Linux-based cloud workloads.

### 🖆 Install NFS Client Utilities

On Debian or Ubuntu:

```bash
sudo apt update

sudo apt install nfs-common -y
```

On RHEL-compatible distributions:

```bash
sudo dnf install nfs-utils -y
```

The package name and service requirements may differ by distribution.

### 🖆 Create a Mount Point

```bash
sudo mkdir -p /mnt/nfs
```

### 🖆 Mount an NFS Export

General syntax:

```bash
sudo mount -t nfs SERVER:/EXPORT_PATH MOUNT_POINT
```

Example:

```bash
sudo mount -t nfs \
  10.0.0.10:/shared \
  /mnt/nfs
```

### 🖆 Specify an NFS Version

Example using NFSv4.1:

```bash
sudo mount -t nfs \
  -o nfsvers=4.1 \
  10.0.0.10:/shared \
  /mnt/nfs
```

The server and storage provider must support the selected protocol version.

### 🖆 Configure NFS Mount Options

Mount options influence connection behavior, performance, and recovery.

Example:

```bash
sudo mount -t nfs \
  -o nfsvers=4.1,hard,timeo=600,retrans=2 \
  10.0.0.10:/shared \
  /mnt/nfs
```

Common options:

| Option | Description |
|---|---|
| `nfsvers=4.1` | Selects NFS version 4.1 |
| `hard` | Retries operations when the server is unavailable |
| `soft` | Allows certain operations to fail after retries |
| `timeo` | Configures the RPC timeout behavior |
| `retrans` | Configures retransmission attempts before further recovery behavior |
| `ro` | Mounts read-only |
| `rw` | Requests read-write access |
| `noatime` | Avoids updating access times where supported |
| `rsize` | Requests a read buffer size |
| `wsize` | Requests a write buffer size |

For many production NFS workloads, a hard mount is preferable to a soft mount because soft mounts can return errors to applications after retransmission limits are reached.

Do not copy mount options blindly. Select them according to the service documentation and application recovery requirements.

# 🗁 Mounting SMB File Shares

SMB is commonly used for Windows-oriented shared storage and enterprise file services.

Linux systems can mount SMB shares using CIFS utilities.

### 🖆 Install CIFS Utilities

On Debian or Ubuntu:

```bash
sudo apt update

sudo apt install cifs-utils -y
```

On RHEL-compatible distributions:

```bash
sudo dnf install cifs-utils -y
```

### 🖆 Create a Mount Point

```bash
sudo mkdir -p /mnt/smb
```

### 🖆 Mount an SMB Share

General syntax:

```bash
sudo mount -t cifs //SERVER/SHARE MOUNT_POINT \
  -o OPTIONS
```

Example:

```bash
sudo mount -t cifs \
  //10.0.0.20/shared \
  /mnt/smb \
  -o username=storageuser
```

The command may prompt for a password depending on the environment and client configuration.

### 🖆 Specify SMB Version

Example:

```bash
sudo mount -t cifs \
  //10.0.0.20/shared \
  /mnt/smb \
  -o username=storageuser,vers=3.1.1
```

The server must support the requested SMB dialect.

### 🖆 Use a Credentials File

Avoid placing passwords directly in shell commands or scripts.

Create a protected credentials file:

```bash
sudo mkdir -p /etc/samba/credentials

sudo nano /etc/samba/credentials/shared
```

Example content:

```text
username=storageuser
password=replace-with-secret
```

Restrict file permissions:

```bash
sudo chmod 600 /etc/samba/credentials/shared
```

Mount using the credentials file:

```bash
sudo mount -t cifs \
  //10.0.0.20/shared \
  /mnt/smb \
  -o credentials=/etc/samba/credentials/shared,vers=3.1.1
```

For production systems, use an appropriate secrets-management mechanism and protect credentials from unauthorized access.

# 🗁 Mounting AWS Elastic File System

Amazon EFS provides managed NFS file storage for compatible Linux workloads.

### 🖆 Prerequisites

Before mounting EFS, verify:

* An EFS file system exists.
* A mount target is available in the client's Availability Zone or an appropriate reachable zone.
* The EC2 instance has network connectivity to the mount target.
* Security groups permit required NFS traffic.
* The client has the necessary NFS utilities or EFS mount helper.
* IAM authorization and encryption settings match the intended access method.

### 🖆 Install the NFS Client

On Amazon Linux:

```bash
sudo dnf install nfs-utils -y
```

Package installation commands depend on the operating system version.

### 🖆 Create a Mount Point

```bash
sudo mkdir -p /mnt/efs
```

### 🖆 Mount EFS Using NFS

Example:

```bash
sudo mount -t nfs4 \
  -o nfsvers=4.1 \
  fs-12345678.efs.us-east-1.amazonaws.com:/ \
  /mnt/efs
```

Replace the example file-system ID and region with the actual EFS DNS name.

### 🖆 Mount Using the EFS Mount Helper

Where the Amazon EFS mount helper is installed:

```bash
sudo mount -t efs \
  fs-12345678:/ \
  /mnt/efs
```

For IAM-authorized mounting, use the provider-supported mount-helper options and configure the required IAM permissions.

### 🖆 Verify the Mount

```bash
findmnt /mnt/efs
```

```bash
df -hT /mnt/efs
```

### 🖆 Persistent EFS Mount

A basic NFS-based `/etc/fstab` entry:

```text
fs-12345678.efs.us-east-1.amazonaws.com:/ /mnt/efs nfs4 defaults,_netdev 0 0
```

For production EFS deployments, consider using the EFS mount helper and its recommended configuration for encryption, IAM authorization, and automatic recovery.

# 🗁 Mounting Azure Files

Azure Files supports SMB and, for supported configurations, NFS.

### 🖆 SMB Mounting on Linux

Install CIFS utilities:

```bash
sudo apt update

sudo apt install cifs-utils -y
```

Create a mount point:

```bash
sudo mkdir -p /mnt/azurefiles
```

The SMB endpoint typically follows this pattern:

```text
//STORAGE_ACCOUNT_NAME.file.core.windows.net/SHARE_NAME
```

Example:

```bash
sudo mount -t cifs \
  //mystorageaccount.file.core.windows.net/sharedfiles \
  /mnt/azurefiles \
  -o vers=3.1.1,username=mystorageaccount
```

Configure authentication using a protected credentials file or an appropriate supported identity-based mechanism.

Azure Files access also depends on networking, storage-account configuration, share permissions, and authentication settings.

### 🖆 Verify the Mount

```bash
findmnt /mnt/azurefiles
```

```bash
ls -la /mnt/azurefiles
```

### 🖆 Persistent Mounting

A persistent SMB mount can be configured through `/etc/fstab`:

```text
//mystorageaccount.file.core.windows.net/sharedfiles /mnt/azurefiles cifs credentials=/etc/samba/credentials/azurefiles,vers=3.1.1,_netdev,nofail 0 0
```

Ensure that the credentials file exists and has restrictive permissions.

Azure Files NFS shares use a different mounting configuration. Verify the supported protocol, network requirements, and export configuration before mounting.

# 🗁 Mounting Google Cloud Filestore

Google Cloud Filestore provides managed NFS storage.

### 🖆 Prerequisites

Verify:

* A Filestore instance exists.
* The client has network connectivity to its IP address.
* The VPC and firewall configuration permit required NFS traffic.
* The NFS export path and protocol version are correct.
* The client has NFS utilities installed.

### 🖆 Install NFS Utilities

On Debian or Ubuntu:

```bash
sudo apt update

sudo apt install nfs-common -y
```

### 🖆 Create a Mount Point

```bash
sudo mkdir -p /mnt/filestore
```

### 🖆 Mount the Export

Example:

```bash
sudo mount -t nfs \
  -o vers=3 \
  10.0.0.10:/vol1 \
  /mnt/filestore
```

The IP address, export name, and protocol version must match the actual Filestore instance and its supported configuration.

### 🖆 Verify

```bash
findmnt /mnt/filestore
```

```bash
df -hT /mnt/filestore
```

### 🖆 Persistent Mounting

Example `/etc/fstab` entry:

```text
10.0.0.10:/vol1 /mnt/filestore nfs defaults,_netdev,nofail 0 0
```

Validate the entry before relying on it during boot.

# 🗁 Persistent Mounting with `/etc/fstab`

By default, manually mounted file systems may not be mounted automatically after a reboot.

Linux provides `/etc/fstab` to define file systems that should be mounted during system startup or when requested.

### 🖆 File Structure

Each entry contains six fields:

```text
<source> <mount-point> <type> <options> <dump> <pass>
```

Example:

```text
10.0.0.10:/shared /mnt/shared nfs defaults,_netdev,nofail 0 0
```

| Field | Meaning |
|---|---|
| Source | Remote server and export |
| Mount point | Local directory |
| Type | File-system type |
| Options | Mount behavior |
| Dump | Legacy backup utility field |
| Pass | File-system check order |

### 🖆 Common Mount Options

| Option | Purpose |
|---|---|
| `defaults` | Uses default mount options |
| `_netdev` | Identifies a network-dependent file system |
| `nofail` | Allows boot to continue if mounting fails |
| `ro` | Requests read-only access |
| `rw` | Requests read-write access |
| `noauto` | Prevents automatic mounting |
| `x-systemd.automount` | Uses systemd automount behavior |
| `x-systemd.device-timeout` | Controls certain device-unit timeout behavior |

For network file systems, `_netdev` helps systemd recognize network dependencies. Exact boot ordering and recovery behavior depend on the systemd configuration.

### 🖆 Test `/etc/fstab`

After editing the file, test its configuration:

```bash
sudo mount -a
```

Inspect mounted file systems:

```bash
findmnt --verify
```

Check the mount:

```bash
findmnt /mnt/shared
```

Always validate `/etc/fstab` before rebooting. An incorrect entry can cause unexpected boot delays or emergency-mode behavior.

# 🗁 Unmounting File Systems

Unmounting detaches a file system from its mount point.

### 🖆 Basic Unmount

```bash
sudo umount /mnt/shared
```

### 🖆 Verify Unmount

```bash
findmnt /mnt/shared
```

If no mount information is returned, the mount point is no longer mounted.

### 🖆 Busy Mount Point

An unmount operation may fail if a process is using the mounted directory.

Inspect open files:

```bash
sudo lsof +D /mnt/shared
```

Inspect processes using the mount:

```bash
sudo fuser -vm /mnt/shared
```

After identifying and safely stopping the relevant processes, retry:

```bash
sudo umount /mnt/shared
```

Do not terminate processes indiscriminately.

### 🖆 Lazy Unmount

A lazy unmount detaches the file system from the directory hierarchy and completes cleanup when references are released.

```bash
sudo umount -l /mnt/shared
```

Use it only when its behavior is appropriate for the recovery scenario. It does not guarantee that all processes have stopped accessing the underlying storage immediately.

# 🗁 Mounting in Container Environments

Containers may need access to shared file systems.

The mounting operation is usually managed by the container platform or orchestrator rather than being performed independently inside every application container.

### 🖆 Docker Bind Mount

A host-mounted file system can be exposed to a container through a bind mount.

Example:

```bash
docker run -d \
  --name web-app \
  -p 8080:80 \
  -v /mnt/shared:/usr/share/nginx/html \
  nginx:stable
```

In this example:

* `/mnt/shared` is the host directory.
* `/usr/share/nginx/html` is the container directory.
* The container accesses the files through the host's mounted file system.

The host must mount the remote storage before the container starts.

### 🖆 Kubernetes Persistent Volume

Kubernetes commonly uses PersistentVolumes, PersistentVolumeClaims, and CSI drivers to manage external storage.

Example PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-files
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: shared-file-storage
  resources:
    requests:
      storage: 100Gi
```

Example Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: file-consumer
spec:
  containers:
    - name: application
      image: nginx:stable
      volumeMounts:
        - name: shared-data
          mountPath: /usr/share/nginx/html/shared
  volumes:
    - name: shared-data
      persistentVolumeClaim:
        claimName: shared-files
```

The StorageClass must reference a compatible CSI driver and provisioner. The storage service must support the requested access mode.

### 🖆 Mounting Workflow

```mermaid
flowchart TD
    A["Create Cloud File System"] --> B["Configure Network Access"]
    B --> C["Install Client Utilities"]
    C --> D["Create Mount Point"]
    D --> E["Mount Remote File System"]
    E --> F{"Mount Successful?"}
    F -->|Yes| G["Verify File Access"]
    F -->|No| H["Inspect Network, Protocol and Permissions"]
    H --> E
    G --> I["Configure Persistent Mount"]
    I --> J["Monitor and Maintain"]
```

# 🗁 Mount Security

Mounting a remote file system creates a connection between a client and shared data.

Security should be applied at the network, identity, protocol, and file-system levels.

### 🖆 Network Restrictions

* Use private network connectivity.
* Restrict NFS access to authorized clients.
* Restrict SMB access to approved networks.
* Avoid exposing file services directly to the public internet.
* Apply firewall and security-group rules.
* Monitor connection attempts.

Common ports:

| Protocol | Common port |
|---|---|
| NFSv4 | TCP 2049 |
| SMB | TCP 445 |

NFSv3 may require additional RPC-related ports depending on the configuration.

### 🖆 Permission Management

Check directory ownership:

```bash
ls -ln /mnt/shared
```

Check current user identity:

```bash
id
```

Avoid making shared directories world-writable simply to resolve permission problems.

### 🖆 Encryption

Use encryption in transit where supported and required.

For example, SMB encryption and provider-specific encrypted connections may be available depending on the service and configuration.

Encryption at rest should also be enabled according to the data-protection requirements.

# 🗁 Mount Performance Optimization

Mount configuration can influence performance and application behavior.

### 🖆 Network Placement

Place compute instances close to the file storage service in the supported network topology.

For example:

* Use the same VPC or connected private network.
* Prefer appropriate regional placement.
* Avoid unnecessary network hops.
* Check cross-zone and cross-region traffic implications.

### 🖆 Protocol Selection

Select the protocol supported by the application and storage service.

Use NFS for compatible Linux-oriented workloads and SMB for Windows-oriented file-sharing workloads.

### 🖆 Mount Options

Tune options according to the provider's documentation.

Potential tuning areas include:

* NFS protocol version.
* Read and write buffer sizes.
* Timeout behavior.
* Retransmission behavior.
* Caching.
* Connection recovery.

Do not assume that larger buffers or more aggressive timeouts always improve performance.

### 🖆 Monitoring

Monitor:

* Mount availability.
* File operation latency.
* Read and write throughput.
* Network errors.
* Client retransmissions.
* Storage service utilization.
* Application-level errors.

# 🗁 Troubleshooting Mount Problems

### 🖆 Mount Command Hangs

Possible causes:

* Server unavailable.
* Network routing problem.
* Firewall blocking traffic.
* DNS resolution failure.
* Storage service outage.
* NFS server not responding.

Useful commands:

```bash
ping 10.0.0.10
```

```bash
nc -zv 10.0.0.10 2049
```

```bash
getent hosts storage.example.internal
```

A successful port check does not prove that authentication, export access, or file operations will work.

### 🖆 Permission Denied

Check:

```bash
id
```

```bash
ls -ld /mnt/shared
```

```bash
ls -ln /mnt/shared
```

Review:

* UID and GID mappings.
* Export permissions.
* SMB share permissions.
* File ACLs.
* Identity configuration.
* Root squashing.
* Provider-level access policies.

### 🖆 Unknown File System Type

Example error:

```text
mount: unknown filesystem type 'nfs'
```

Install the appropriate client utilities.

Debian or Ubuntu:

```bash
sudo apt install nfs-common -y
```

For SMB:

```bash
sudo apt install cifs-utils -y
```

### 🖆 Stale File Handle

Inspect the mount:

```bash
findmnt -t nfs,nfs4
```

Review kernel messages:

```bash
dmesg | tail -50
```

If the file-system state is no longer valid, coordinate application access and remount according to the provider's recovery guidance.

### 🖆 Mount Fails After Reboot

Check:

```bash
systemctl status remote-fs.target
```

Inspect system logs:

```bash
journalctl -b -u remote-fs.target
```

Verify `/etc/fstab`:

```bash
sudo findmnt --verify
```

Confirm that network connectivity and required credentials are available when the mount is attempted.

# 🗁 Best Practices

* Use provider-supported mount instructions.
* Verify network connectivity before mounting.
* Install the correct NFS or SMB client utilities.
* Use explicit protocol versions when required.
* Protect credentials and secret files.
* Prefer private networking.
* Use least-privilege access permissions.
* Configure persistent mounts carefully.
* Use `_netdev` for network-dependent mounts where appropriate.
* Validate `/etc/fstab` before rebooting.
* Understand hard and soft NFS mount behavior.
* Monitor network and file-system performance.
* Test application behavior during storage interruptions.
* Avoid unmounting file systems while applications are actively using them.
* Validate container and Kubernetes storage-driver compatibility.
* Document recovery and remount procedures.

# 🗁 Practical Lab: Mount and Manage a Cloud NFS Share

This lab assumes an accessible NFS server and a Linux client.

### 🖆 Lab Requirements

* A Linux virtual machine.
* An accessible NFS server.
* A configured NFS export.
* Network connectivity between client and server.
* Administrative access to the Linux client.

Example values:

| Component | Value |
|---|---|
| NFS server | `10.0.0.10` |
| NFS export | `/shared` |
| Mount point | `/mnt/cloud-share` |
| Protocol | NFS |

### 🖆 Step 1: Install Client Utilities

```bash
sudo apt update

sudo apt install nfs-common -y
```

### 🖆 Step 2: Create the Mount Point

```bash
sudo mkdir -p /mnt/cloud-share
```

### 🖆 Step 3: Verify Server Connectivity

```bash
ping 10.0.0.10
```

Check the NFS port:

```bash
nc -zv 10.0.0.10 2049
```

### 🖆 Step 4: Mount the NFS Export

```bash
sudo mount -t nfs \
  -o nfsvers=4.1 \
  10.0.0.10:/shared \
  /mnt/cloud-share
```

### 🖆 Step 5: Verify the Mount

```bash
findmnt /mnt/cloud-share
```

```bash
df -hT /mnt/cloud-share
```

### 🖆 Step 6: Test File Operations

Create a file:

```bash
echo "Cloud file storage test" | \
  sudo tee /mnt/cloud-share/test.txt
```

Read the file:

```bash
cat /mnt/cloud-share/test.txt
```

List directory contents:

```bash
ls -la /mnt/cloud-share
```

If a write fails, inspect server-side ownership and export permissions rather than broadly weakening access controls.

### 🖆 Step 7: Configure Automatic Mounting

Edit:

```bash
sudo nano /etc/fstab
```

Add:

```text
10.0.0.10:/shared /mnt/cloud-share nfs defaults,_netdev,nofail 0 0
```

Test:

```bash
sudo mount -a
```

Verify:

```bash
findmnt /mnt/cloud-share
```

### 🖆 Step 8: Unmount the Share

```bash
sudo umount /mnt/cloud-share
```

Verify:

```bash
findmnt /mnt/cloud-share
```

### 🖆 Step 9: Remove the Persistent Entry

If the lab is complete and the mount should no longer be persistent, remove the corresponding entry from `/etc/fstab`.

# 🗁 Knowledge Check

1. What is a mount point?
2. What does the Linux `mount` command do?
3. What is the difference between NFS and SMB mounting?
4. Why are NFS client utilities required?
5. What is the purpose of `/etc/fstab`?
6. What does the `_netdev` mount option indicate?
7. Why should passwords not be placed directly in shell commands?
8. How can you identify processes using a mounted directory?
9. What is the purpose of a Kubernetes CSI driver?
10. Why should mount options be tested before production deployment?

# 🗁 Summary

Mounting connects a remote file system to a local directory so applications can access shared files through familiar file operations.

Cloud file systems commonly use NFS or SMB, depending on the operating system and workload requirements.

Reliable mounting requires correct network configuration, client utilities, protocol compatibility, authentication, permissions, persistent mount configuration, and monitoring.

A properly configured mount allows cloud workloads to access centralized file storage while maintaining predictable operational and security behavior.
