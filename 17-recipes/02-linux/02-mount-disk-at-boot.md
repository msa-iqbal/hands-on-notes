# Mount a Disk Automatically at Boot in Linux

Linux allows filesystems to be mounted automatically during system startup. This is commonly configured through the `/etc/fstab` (filesystem table) file.

Persistent mounting is useful for data disks, backup storage, application directories, and other filesystems that must remain available after a reboot.

This recipe explains how to identify a filesystem, retrieve its UUID, configure `/etc/fstab`, validate the configuration, and verify automatic mounting.

The examples use Ubuntu and an ext4 filesystem.

# 🗁 Objectives

After completing this recipe, you should be able to:

* Understand the purpose and structure of `/etc/fstab`.
* Identify filesystem UUIDs and filesystem types.
* Create a permanent mount point.
* Configure automatic mounting using UUIDs.
* Understand common mount options.
* Validate an `/etc/fstab` configuration.
* Test persistent mounting without rebooting.
* Troubleshoot boot-time mounting problems.

# 🗁 Prerequisites

* A Linux system with terminal access.
* An account with `sudo` privileges.
* A partition containing a valid filesystem.
* Basic knowledge of Linux disk management.
* Familiarity with commands such as `lsblk`, `blkid`, `mount`, and `findmnt`.

This recipe assumes that the target partition already exists and has a filesystem. For disk partitioning and formatting, refer to `01-mount-disk.md`.

# 🗁 Understand Persistent Mounting

A normal mount command attaches a filesystem to a directory temporarily.

For example:

```bash
sudo mount /dev/sdb1 /mnt/data
```

This mount generally disappears after a reboot because it was not registered in the system's persistent mount configuration.

The `/etc/fstab` file tells Linux which filesystems should be mounted and how they should be mounted.

The general workflow is:

```mermaid
flowchart TD
    A["Identify Storage Partition"] --> B["Retrieve Filesystem UUID"]
    B --> C["Create Mount Point"]
    C --> D["Back Up /etc/fstab"]
    D --> E["Add Persistent Mount Entry"]
    E --> F["Validate Configuration"]
    F --> G{"Configuration Valid?"}
    G -->|No| H["Correct Configuration"]
    H --> F
    G -->|Yes| I["Test Mount"]
    I --> J["Verify Filesystem"]
    J --> K["Reboot and Confirm"]
```

# 🗁 Step 1: Identify the Target Partition

List available block devices:

```bash
lsblk
```

For detailed filesystem information:

```bash
lsblk -f
```

Example output:

```text
NAME   FSTYPE FSVER LABEL UUID                                 MOUNTPOINTS
sda
├─sda1 vfat   FAT32       1234-ABCD                            /boot/efi
└─sda2 ext4   1.0         11111111-2222-3333-4444-555555555555 /
sdb
└─sdb1 ext4   1.0   DATA  aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee
```

In this example:

* `/dev/sda` is the operating system disk.
* `/dev/sda1` is the EFI system partition.
* `/dev/sda2` contains the root filesystem.
* `/dev/sdb1` is the additional data partition.
* `/dev/sdb1` uses ext4 and is not currently mounted.

Confirm that `/dev/sdb1` is the intended partition before continuing.

# 🗁 Step 2: Retrieve the Filesystem UUID

A UUID (Universally Unique Identifier) identifies a filesystem.

Device names such as `/dev/sdb1` can change depending on device detection order. UUIDs provide a more reliable identifier for persistent mount configurations.

Retrieve the UUID:

```bash
sudo blkid /dev/sdb1
```

Example output:

```text
/dev/sdb1: LABEL="DATA" UUID="aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee" TYPE="ext4"
```

You can also retrieve only the UUID:

```bash
sudo blkid -s UUID -o value /dev/sdb1
```

Expected output:

```text
aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee
```

Store the actual UUID from your system. The UUID in this recipe is only an example.

# 🗁 Step 3: Create the Mount Point

Create a directory where the filesystem will be mounted:

```bash
sudo mkdir -p /mnt/data
```

Verify the directory:

```bash
ls -ld /mnt/data
```

A mount point should exist before mounting the filesystem.

Common mount point conventions include:

| Mount point | Typical purpose |
|---|---|
| `/mnt/data` | General-purpose data storage |
| `/mnt/backup` | Backup storage |
| `/srv/storage` | Application and service data |
| `/data` | Dedicated data directory |
| `/media/storage` | Removable storage |

Choose a consistent path that matches the intended use of the filesystem.

# 🗁 Step 4: Back Up the Existing fstab File

Before modifying system mount configuration, create a backup.

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

Verify the backup:

```bash
ls -l /etc/fstab.backup
```

Display the current configuration:

```bash
cat /etc/fstab
```

Or edit it using:

```bash
sudo nano /etc/fstab
```

Keeping a backup makes it easier to recover from configuration mistakes.

# 🗁 Step 5: Understand the fstab Structure

Each active entry in `/etc/fstab` contains six fields.

General syntax:

```text
<file-system> <mount-point> <type> <options> <dump> <pass>
```

The fields are separated by whitespace.

| Field | Description |
|---|---|
| File system | Device, UUID, LABEL, or another supported filesystem source |
| Mount point | Directory where the filesystem will be attached |
| Type | Filesystem type, such as `ext4`, `xfs`, or `vfat` |
| Options | Mount behavior and configuration options |
| Dump | Legacy backup utility setting, usually `0` |
| Pass | Filesystem check order used by `fsck` during boot |

Example:

```text
UUID=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /mnt/data ext4 defaults 0 2
```

Explanation:

* `UUID=...` identifies the filesystem.
* `/mnt/data` is the mount point.
* `ext4` specifies the filesystem type.
* `defaults` enables standard mount options.
* `0` disables the legacy `dump` backup flag.
* `2` requests filesystem checking after the root filesystem.

For the root filesystem, the pass value is normally `1`. Other filesystems that should be checked are commonly assigned `2`. Use `0` when filesystem checking is not desired or appropriate.

# 🗁 Step 6: Add the Persistent Mount Entry

Open the configuration file:

```bash
sudo nano /etc/fstab
```

Add a new line at the end:

```text
UUID=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /mnt/data ext4 defaults 0 2
```

Replace the example UUID with the actual UUID retrieved from your system.

Save the file.

The configuration now instructs Linux to mount the filesystem at `/mnt/data` during startup.

**Important:** Do not replace or remove existing system entries. An invalid `/etc/fstab` configuration can cause startup delays or boot problems.

# 🗁 Step 7: Understand Common Mount Options

The `options` field controls how the filesystem is mounted.

Common options include:

| Option | Description |
|---|---|
| `defaults` | Uses the standard mount options |
| `rw` | Mounts the filesystem read-write |
| `ro` | Mounts the filesystem read-only |
| `noatime` | Avoids updating file access timestamps on reads |
| `relatime` | Updates access timestamps according to relative-time rules |
| `nosuid` | Ignores set-user-ID and set-group-ID bits |
| `nodev` | Prevents interpretation of device files |
| `noexec` | Prevents direct execution of binaries on the filesystem |
| `nofail` | Does not make a missing filesystem a boot failure |
| `auto` | Allows automatic mounting through normal mount processing |
| `noauto` | Prevents automatic mounting through normal mount processing |
| `user` | Allows a non-root user to mount the filesystem |
| `users` | Allows any user to mount and unmount the filesystem |
| `x-systemd.device-timeout=` | Controls how long systemd waits for a device to appear |

For a typical internal data disk:

```text
UUID=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /mnt/data ext4 defaults 0 2
```

For a removable or optional disk that should not prevent normal boot when absent:

```text
UUID=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /mnt/data ext4 defaults,nofail 0 2
```

You can also set a device detection timeout:

```text
UUID=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /mnt/data ext4 defaults,nofail,x-systemd.device-timeout=10s 0 2
```

Choose options according to the storage device and application requirements. Do not use `nofail` indiscriminately for filesystems that are essential to an application's operation.

# 🗁 Step 8: Validate the fstab Configuration

After editing `/etc/fstab`, validate the file before rebooting.

Run:

```bash
sudo findmnt --verify
```

This checks the configuration for problems such as invalid entries and mount-point issues.

You can also run:

```bash
sudo mount -a
```

This attempts to mount filesystems configured for automatic mounting, excluding entries marked `noauto`.

If the command returns without errors, the configuration has passed an initial mount test.

For more detailed diagnostics:

```bash
sudo mount -av
```

This displays the mount operations performed.

Do not reboot until configuration errors have been corrected.

# 🗁 Step 9: Test the Persistent Mount

Check the mount point:

```bash
findmnt /mnt/data
```

Check filesystem capacity:

```bash
df -hT /mnt/data
```

Check the source device and UUID:

```bash
lsblk -f
```

You can also test the configuration by unmounting and mounting again.

Unmount:

```bash
sudo umount /mnt/data
```

Mount all eligible filesystems defined in `/etc/fstab`:

```bash
sudo mount -a
```

Verify:

```bash
findmnt /mnt/data
```

If the filesystem mounts successfully, the `/etc/fstab` entry is working.

# 🗁 Step 10: Test After Reboot

After validating the configuration, restart the system:

```bash
sudo reboot
```

After logging in, verify the filesystem:

```bash
findmnt /mnt/data
```

Check its available capacity:

```bash
df -h /mnt/data
```

Check block device information:

```bash
lsblk -f
```

Confirm that:

* The filesystem is mounted at `/mnt/data`.
* The expected partition is the mount source.
* The filesystem type is correct.
* Read and write access works as intended.

Create a test file if the filesystem is intended to be writable:

```bash
touch /mnt/data/boot-mount-test.txt
```

Verify it:

```bash
ls -l /mnt/data/boot-mount-test.txt
```

The disk is now configured for automatic mounting during startup.

# 🗁 Configure Ownership and Permissions

Persistent mounting does not automatically assign directory ownership to a particular user.

For an ext4 filesystem, ownership and permissions are stored in the filesystem itself.

Inspect the mount point:

```bash
ls -ld /mnt/data
```

To assign ownership to the current user:

```bash
sudo chown "$USER":"$(id -gn)" /mnt/data
```

Set appropriate permissions:

```bash
sudo chmod 755 /mnt/data
```

For a shared storage directory, create a dedicated group:

```bash
sudo groupadd storage
sudo usermod -aG storage username
sudo chown root:storage /mnt/data
sudo chmod 2775 /mnt/data
```

Replace `username` with the actual account name.

Users may need to log out and back in before new group membership becomes active.

For filesystems such as FAT32 and exFAT, conventional Unix ownership and permission metadata may not be stored in the same way as ext4. In those cases, mount options such as `uid`, `gid`, `umask`, `fmask`, and `dmask` may be needed, depending on the filesystem driver.

# 🗁 Mounting with a Filesystem Label

UUIDs are recommended for persistent mounting, but filesystem labels are another supported identifier.

Inspect filesystem labels:

```bash
lsblk -f
```

Or:

```bash
sudo blkid
```

If the partition has the label `DATA`, an fstab entry can use:

```text
LABEL=DATA /mnt/data ext4 defaults 0 2
```

Labels should be unique among filesystems that may be visible to the system. UUIDs are generally preferable when duplicate labels are possible.

# 🗁 Troubleshooting Common Problems

# 🗁 Invalid UUID

**Symptom:**

```text
mount: /mnt/data: can't find UUID=...
```

**Possible causes:**

* Incorrect UUID in `/etc/fstab`.
* The partition was reformatted and received a new UUID.
* The storage device is disconnected.
* The filesystem is not detected.

Inspect current UUIDs:

```bash
sudo blkid
```

Compare the output with the `/etc/fstab` entry.

Correct the UUID and validate again:

```bash
sudo findmnt --verify
sudo mount -a
```

# 🗁 Mount Point Does Not Exist

**Symptom:**

```text
mount: /mnt/data: mount point does not exist
```

Create the directory:

```bash
sudo mkdir -p /mnt/data
```

Then retry:

```bash
sudo mount -a
```

# 🗁 Wrong Filesystem Type

**Symptom:**

```text
mount: wrong fs type, bad option, bad superblock
```

Inspect the actual filesystem type:

```bash
sudo blkid /dev/sdb1
```

Make sure the filesystem type in `/etc/fstab` matches the detected type.

For example:

```text
UUID=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /mnt/data ext4 defaults 0 2
```

Do not assume that every partition uses ext4.

# 🗁 Boot Delays Caused by a Missing Disk

A system may wait for a configured device that is not connected or available.

For optional storage, consider:

```text
UUID=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /mnt/data ext4 defaults,nofail,x-systemd.device-timeout=10s 0 2
```

This tells systemd not to treat the missing device as a mandatory boot dependency and limits the device wait time.

Use this only when the filesystem is genuinely optional.

# 🗁 Filesystem Is Mounted Read-Only

Inspect mount options:

```bash
findmnt -no OPTIONS /mnt/data
```

Check system messages:

```bash
dmesg | tail -100
```

Possible causes include filesystem errors, device problems, or a read-only option in `/etc/fstab`.

Investigate the underlying issue before attempting a read-write remount.

# 🗁 Recover from an Incorrect fstab Entry

If the system fails to mount a filesystem during startup, inspect the boot logs:

```bash
journalctl -b
```

Filter relevant messages:

```bash
journalctl -b | grep -Ei 'mount|fstab|filesystem'
```

If the system enters emergency mode, use the available recovery shell to inspect `/etc/fstab`.

Restore the backup if appropriate:

```bash
sudo cp /etc/fstab.backup /etc/fstab
```

Alternatively, edit the file and correct or comment out the invalid entry.

Then validate:

```bash
sudo findmnt --verify
```

Once the configuration is corrected, reboot:

```bash
sudo reboot
```

# 🗁 Useful Commands Reference

| Command | Purpose |
|---|---|
| `lsblk -f` | List devices, filesystems, UUIDs, and mount points |
| `sudo blkid` | Display filesystem identifiers |
| `sudo blkid -s UUID -o value /dev/sdb1` | Retrieve a specific filesystem UUID |
| `findmnt` | Inspect mounted filesystems |
| `sudo findmnt --verify` | Validate fstab configuration |
| `sudo mount -a` | Mount eligible fstab entries |
| `sudo mount -av` | Mount eligible entries with verbose output |
| `sudo umount /mnt/data` | Unmount a filesystem |
| `df -hT` | Display filesystem capacity and type |
| `journalctl -b` | Inspect current boot logs |
| `systemctl daemon-reload` | Reload systemd manager configuration |

After editing `/etc/fstab`, systemd-based distributions may require a manager reload to synchronize generated mount units:

```bash
sudo systemctl daemon-reload
```

# 🗁 Best Practices

* Use UUIDs rather than `/dev/sdX` device names for persistent mounting.
* Back up `/etc/fstab` before editing it.
* Verify filesystem types and UUIDs before adding entries.
* Ensure mount-point directories exist.
* Validate configuration with `findmnt --verify`.
* Test with `mount -a` before rebooting.
* Use `nofail` only for optional filesystems.
* Choose filesystem check order appropriately.
* Avoid duplicate or conflicting mount entries.
* Use meaningful mount-point names.
* Configure ownership and permissions separately from mount configuration.
* Monitor boot logs when a filesystem fails to mount.
* Keep a recovery path for systems with critical storage dependencies.

# 🗁 Completion Checklist

* [ ] Identify the correct storage partition.
* [ ] Retrieve and verify its filesystem UUID.
* [ ] Create the permanent mount point.
* [ ] Back up `/etc/fstab`.
* [ ] Understand the six fstab fields.
* [ ] Add the UUID-based mount entry.
* [ ] Select appropriate mount options.
* [ ] Validate the configuration.
* [ ] Test with `mount -a`.
* [ ] Verify the mounted filesystem.
* [ ] Configure ownership and permissions.
* [ ] Reboot and confirm automatic mounting.

# 🗁 Summary

The `/etc/fstab` file configures persistent filesystem mounting in Linux.

A typical UUID-based entry looks like this:

```text
UUID=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /mnt/data ext4 defaults 0 2
```

The essential workflow is:

```bash
# Identify filesystem UUID
sudo blkid /dev/sdb1

# Create mount point
sudo mkdir -p /mnt/data

# Back up fstab
sudo cp /etc/fstab /etc/fstab.backup

# Edit persistent mount configuration
sudo nano /etc/fstab

# Validate configuration
sudo findmnt --verify

# Test all eligible fstab entries
sudo mount -a

# Verify the mount
findmnt /mnt/data

# Inspect filesystem capacity
df -hT /mnt/data
```

Using UUID-based entries makes persistent storage configuration more reliable across reboots and device detection changes.

The next recipe explains how to create and manage a custom systemd service for running applications and scripts as background services.
