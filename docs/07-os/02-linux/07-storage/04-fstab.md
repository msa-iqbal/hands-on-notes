# Configure Persistent Filesystem Mounts with /etc/fstab

The `/etc/fstab` file defines filesystems and storage devices that Linux should mount automatically.

Unlike manually mounting a filesystem with the `mount` command, entries in `/etc/fstab` provide persistent mount configuration.

The system uses this configuration during boot, and administrators can also apply it manually without rebooting.

For example, a separate data partition can be configured to mount automatically at `/data`.

```text
/dev/sdb1
    │
    └── ext4 filesystem
            │
            └── Automatically mounted at /data
```

Understanding `/etc/fstab` is essential for Linux administration, server storage management, and reliable system startup.

# 🗁 Understand the /etc/fstab File

The `/etc/fstab` file is a system configuration file containing filesystem mount definitions.

Its location is:

```bash
/etc/fstab
```

View the file:

```bash
cat /etc/fstab
```

Open it for editing:

```bash
sudo nano /etc/fstab
```

A typical configuration may look like this:

```fstab
# <file system>  <mount point>  <type>  <options>  <dump>  <pass>
UUID=1111-2222    /              ext4    errors=remount-ro  0  1
UUID=3333-4444    /home          ext4    defaults           0  2
UUID=5555-6666    /data          ext4    defaults           0  2
```

Each non-comment line describes a filesystem mount.

# 🗁 Understand the Six fstab Fields

Every `/etc/fstab` entry contains six fields.

| Field | Name | Purpose |
|---|---|---|
| 1 | Device | Filesystem source, UUID, LABEL, or other identifier |
| 2 | Mount point | Directory where the filesystem is mounted |
| 3 | Filesystem type | Filesystem format |
| 4 | Mount options | Mount behavior and configuration |
| 5 | Dump | Legacy backup utility field |
| 6 | Pass | Filesystem check order during boot |

Example:

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /data ext4 defaults 0 2
```

Breakdown:

* `UUID=12345678-abcd-1234-abcd-123456789abc`: Identifies the filesystem.
* `/data`: Mount point.
* `ext4`: Filesystem type.
* `defaults`: Standard mount options.
* `0`: Disables the legacy dump backup flag.
* `2`: Checks the filesystem after the root filesystem during applicable boot-time checks.

# 🗁 Understand the Device Field

The first field identifies the filesystem to mount.

You can specify a filesystem using different identifiers.

**Using a device path:**

```fstab
/dev/sdb1 /data ext4 defaults 0 2
```

**Using a UUID:**

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /data ext4 defaults 0 2
```

**Using a filesystem label:**

```fstab
LABEL=DATA /data ext4 defaults 0 2
```

**Using a PARTUUID:**

```fstab
PARTUUID=12345678-01 /data ext4 defaults 0 2
```

UUIDs are generally preferable to device paths because device names such as `/dev/sdb1` can change depending on device detection order.

Remember that UUID identifies a filesystem, whereas PARTUUID identifies a partition-table entry.

# 🗁 Find Filesystem UUIDs

Use `blkid` to display filesystem identifiers:

```bash
sudo blkid
```

Inspect a particular partition:

```bash
sudo blkid /dev/sdb1
```

Example:

```text
/dev/sdb1: UUID="12345678-abcd-1234-abcd-123456789abc" TYPE="ext4"
```

Display filesystem information with `lsblk`:

```bash
lsblk -f
```

Display UUIDs and partition identifiers:

```bash
lsblk -o NAME,FSTYPE,UUID,PARTUUID,LABEL,MOUNTPOINTS
```

Copy the correct filesystem UUID into the appropriate `/etc/fstab` entry.

# 🗁 Understand the Mount Point Field

The second field specifies the directory where the filesystem will be mounted.

For example:

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /data ext4 defaults 0 2
```

Here, `/data` is the mount point.

Create it before applying the configuration:

```bash
sudo mkdir -p /data
```

The mount point must be a suitable directory.

For a filesystem mounted at `/data`, files previously stored in the underlying `/data` directory become hidden while the filesystem is mounted. They are not automatically deleted.

# 🗁 Understand the Filesystem Type Field

The third field specifies the filesystem type.

Common examples:

| Type | Description |
|---|---|
| `ext4` | General-purpose Linux filesystem |
| `xfs` | High-performance Linux filesystem |
| `btrfs` | Linux filesystem with advanced features |
| `vfat` | FAT filesystem support |
| `exfat` | Extended FAT filesystem |
| `ntfs` | Windows NT filesystem |
| `swap` | Swap area |
| `nfs` | Network filesystem |
| `cifs` | SMB/CIFS network filesystem |
| `auto` | Attempt automatic filesystem detection |

Example:

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /data ext4 defaults 0 2
```

The declared type should match the actual filesystem.

# 🗁 Understand Mount Options

The fourth field controls how the filesystem is mounted.

Common options include:

| Option | Purpose |
|---|---|
| `defaults` | Use standard default mount options |
| `ro` | Mount read-only |
| `rw` | Mount read-write |
| `noatime` | Avoid access-time updates |
| `relatime` | Update access times under certain conditions |
| `noexec` | Prevent execution of programs from the mount |
| `nosuid` | Ignore set-user-ID and set-group-ID bits |
| `nodev` | Ignore device files on the mount |
| `nofail` | Do not make boot depend on successful mounting |
| `user` | Allow an ordinary user to mount the filesystem |
| `users` | Allow users to mount and unmount the filesystem |
| `auto` | Include the filesystem in normal automatic mounting |
| `noauto` | Do not mount automatically |
| `_netdev` | Treat the filesystem as network-dependent |
| `sync` | Perform filesystem operations synchronously |
| `async` | Allow asynchronous filesystem operations |

Multiple options are separated by commas.

Example:

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /data ext4 rw,noatime 0 2
```

Do not add options without understanding their effect on the filesystem and its workload.

# 🗁 Understand the Dump Field

The fifth field is used by the legacy `dump` backup utility.

Common values:

* `0`: Do not include the filesystem in dump-based backup scheduling.
* `1`: Include it in dump-based backup scheduling.

Most modern Linux configurations use:

```text
0
```

This field does not configure ordinary backup software or automatic snapshots.

# 🗁 Understand the Pass Field

The sixth field controls the order of filesystem checks performed by `fsck` during applicable boot-time checks.

Common values:

| Value | Meaning |
|---|---|
| `0` | Do not perform this automatic filesystem check |
| `1` | Root filesystem check |
| `2` | Other filesystem checks |

Typical examples:

```fstab
UUID=ROOT-UUID / ext4 errors=remount-ro 0 1
UUID=HOME-UUID /home ext4 defaults 0 2
UUID=DATA-UUID /data ext4 defaults 0 2
```

The root filesystem is normally assigned `1`.

Other filesystems that should be checked are commonly assigned `2`.

Actual filesystem-check behavior depends on the filesystem, distribution, and boot configuration.

# 🗁 Back Up /etc/fstab Before Editing

Before modifying `/etc/fstab`, create a backup.

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
```

Verify the backup:

```bash
ls -l /etc/fstab*
```

If an incorrect edit causes mounting problems, the backup can help restore the previous configuration.

Restore it if necessary:

```bash
sudo cp -a /etc/fstab.backup /etc/fstab
```

Always verify the restored file before rebooting.

# 🗁 Configure a Persistent Data Partition

Assume a dedicated partition has been created and formatted as ext4.

The device is:

```text
/dev/sdb1
```

**Step 1: Identify the filesystem**

```bash
lsblk -f
```

**Step 2: Find its UUID**

```bash
sudo blkid /dev/sdb1
```

Example:

```text
UUID="12345678-abcd-1234-abcd-123456789abc" TYPE="ext4"
```

**Step 3: Create the mount point**

```bash
sudo mkdir -p /data
```

**Step 4: Back up the configuration**

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
```

**Step 5: Edit `/etc/fstab`**

```bash
sudo nano /etc/fstab
```

Add an entry using the actual UUID:

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /data ext4 defaults 0 2
```

**Step 6: Validate the configuration**

```bash
sudo findmnt --verify --verbose
```

**Step 7: Apply the configuration**

```bash
sudo systemctl daemon-reload
sudo mount /data
```

**Step 8: Verify the mount**

```bash
findmnt /data
```

Check filesystem capacity:

```bash
df -hT /data
```

If the mount succeeds and the source is correct, the configuration is working.

# 🗁 Mount All Filesystems from fstab

Use the following command to mount eligible filesystems defined in `/etc/fstab`:

```bash
sudo mount -a
```

This is one of the most useful commands after editing `/etc/fstab`.

It attempts to mount entries that are not already mounted and are eligible for automatic mounting.

It does not normally mount entries configured with `noauto`.

Verify:

```bash
findmnt --verify
```

Then inspect the resulting mounts:

```bash
findmnt
```

Do not treat a successful command exit as a substitute for checking that every expected filesystem is mounted correctly.

# 🗁 Understand systemd and fstab

On systems using systemd, `/etc/fstab` entries are integrated into systemd's mount-unit management.

Systemd can generate mount units from filesystem entries.

After changing `/etc/fstab`, reload systemd's configuration:

```bash
sudo systemctl daemon-reload
```

List generated mount units:

```bash
systemctl list-units --type=mount
```

List generated mount-unit files:

```bash
systemctl list-unit-files --type=mount
```

Inspect a mount unit:

```bash
systemctl status data.mount
```

For the mount point `/data`, the generated unit name is normally:

```text
data.mount
```

For nested mount points, systemd escapes path components when constructing unit names.

# 🗁 Understand nofail

The `nofail` option allows a system to continue booting when an optional filesystem cannot be mounted.

Example:

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /backup ext4 defaults,nofail 0 2
```

This can be useful for:

* Optional backup disks.
* Removable storage.
* Secondary data drives.
* External storage that may not always be connected.

It is not appropriate for every filesystem.

For example, a required application data filesystem should not automatically be treated as optional if services depend on it.

# 🗁 Understand noauto

The `noauto` option prevents a filesystem from being mounted automatically by normal `mount -a` processing.

Example:

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /mnt/archive ext4 noauto 0 0
```

Mount it manually when needed:

```bash
sudo mount /mnt/archive
```

Because the entry exists in `/etc/fstab`, the `mount` command can use its configured source, type, and options.

This is useful for rarely accessed disks and removable storage.

# 🗁 Configure Removable Storage

An external disk can be configured using its UUID.

Example:

```fstab
UUID=12345678-abcd-1234-abcd-123456789abc /mnt/external ext4 noauto,nofail,rw 0 0
```

Create the mount point:

```bash
sudo mkdir -p /mnt/external
```

Mount when needed:

```bash
sudo mount /mnt/external
```

Unmount after use:

```bash
sudo umount /mnt/external
```

The `noauto` option avoids normal automatic mounting, while `nofail` helps prevent an unavailable optional device from disrupting boot.

# 🗁 Configure a Swap Partition in fstab

Swap partitions can also be configured in `/etc/fstab`.

Example:

```fstab
UUID=SWAP-UUID none swap sw 0 0
```

The fields mean:

* `UUID=SWAP-UUID`: Identifies the swap area.
* `none`: No filesystem mount point is required.
* `swap`: Declares the entry as swap.
* `sw`: Standard swap option.
* `0`: Dump field.
* `0`: Filesystem check field.

Inspect active swap:

```bash
swapon --show
```

Activate configured swap entries:

```bash
sudo swapon -a
```

Deactivate all active swap areas:

```bash
sudo swapoff -a
```

Only deactivate swap when sufficient memory and system conditions allow it.

# 🗁 Configure a Network Filesystem

Network filesystems can also be defined in `/etc/fstab`.

Example NFS entry:

```fstab
SERVER:/export/data /mnt/nfs nfs defaults,_netdev,nofail 0 0
```

Example CIFS entry:

```fstab
//SERVER/share /mnt/share cifs credentials=/root/.smbcredentials,_netdev,nofail 0 0
```

The examples require the appropriate network filesystem client packages and a correctly configured server.

A protected CIFS credentials file might contain:

```text
username=YOUR_USERNAME
password=YOUR_PASSWORD
```

Create and restrict its permissions:

```bash
sudo install -m 600 /dev/null /root/.smbcredentials
sudo nano /root/.smbcredentials
```

Avoid storing network passwords directly in `/etc/fstab`.

Network mount options, authentication, and availability depend on the protocol and environment.

# 🗁 Understand Mount Dependencies

Some filesystems must be mounted before applications or services can use them.

For example:

```text
/data
  │
  ├── Application data
  ├── Database files
  └── Backup files
```

If a database expects its files under `/data`, starting the database before the filesystem is mounted can cause serious operational problems.

Systemd uses mount dependencies and generated mount units to coordinate startup.

Inspect the mount unit:

```bash
systemctl status data.mount
```

Inspect a service:

```bash
systemctl status YOUR-SERVICE
```

Service-specific mount dependencies can be configured using systemd unit directives such as:

```ini
RequiresMountsFor=/data
```

This directive requests the mounts needed to access the specified path before starting the service.

It is useful when an application depends on a separate data filesystem.

# 🗁 Validate fstab Configuration

Always validate `/etc/fstab` after editing.

Run:

```bash
sudo findmnt --verify --verbose
```

This checks entries for various configuration problems.

Test mounting:

```bash
sudo mount -a
```

Inspect expected mount points:

```bash
findmnt --target /data
```

Inspect all mounts:

```bash
findmnt
```

Check systemd mount-unit information:

```bash
systemctl list-units --type=mount
```

A configuration should be validated before rebooting, especially when it affects the root filesystem, boot partitions, or required application storage.

# 🗁 Troubleshoot fstab Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Boot enters emergency mode | Invalid or unavailable required mount | Inspect `/etc/fstab` |
| Mount fails | Incorrect UUID or device identifier | Run `blkid` |
| Mount point is missing | Directory does not exist | Create the directory |
| Wrong filesystem type | Incorrect type field | Check `lsblk -f` |
| `mount -a` fails | Invalid options or malformed entry | Run `findmnt --verify` |
| External disk delays boot | Required device is unavailable | Consider `nofail` or `noauto` |
| Filesystem does not mount | `noauto` is configured | Mount it manually |
| Service cannot access data | Required mount is unavailable | Inspect mount and service dependencies |
| Duplicate mount behavior | Multiple entries reference the same filesystem or target | Inspect `/etc/fstab` and `findmnt` |

Useful commands:

```bash
cat /etc/fstab
```

```bash
sudo blkid
```

```bash
lsblk -f
```

```bash
sudo findmnt --verify --verbose
```

```bash
sudo mount -av
```

```bash
systemctl --failed
```

```bash
sudo journalctl -b -p err
```

# 🗁 Recover from an Incorrect fstab Configuration

An invalid `/etc/fstab` entry can prevent normal boot completion.

If the system reaches emergency mode:

**Step 1: Access the emergency shell**

Use the available recovery shell or system recovery environment.

**Step 2: Inspect the configuration**

```bash
cat /etc/fstab
```

**Step 3: Identify the problematic entry**

Check:

* Device identifiers.
* Mount-point paths.
* Filesystem types.
* Mount options.
* Missing devices.
* Duplicate entries.

**Step 4: Restore the backup if necessary**

```bash
cp -a /etc/fstab.backup /etc/fstab
```

If the root filesystem is mounted read-only, it may need to be remounted read-write before editing:

```bash
mount -o remount,rw /
```

**Step 5: Validate the repaired file**

```bash
findmnt --verify --verbose
```

**Step 6: Continue recovery**

Depending on the recovery environment, reboot or continue the system startup process.

Do not remove required root or boot filesystem entries merely to bypass a mounting problem.

# 🗁 Understand Common fstab Mistakes

**Using the wrong UUID**

An entry may reference a filesystem that no longer exists or has been replaced.

Check:

```bash
sudo blkid
```

**Using the wrong filesystem type**

An ext4 partition declared as XFS will not mount correctly.

Check:

```bash
lsblk -f
```

**Forgetting to create the mount point**

Create the directory:

```bash
sudo mkdir -p /data
```

**Using incorrect field order**

An entry must follow the six-field format:

```fstab
UUID=DEVICE-UUID /data ext4 defaults 0 2
```

**Using invalid mount options**

Options must be supported by the filesystem and mount implementation.

**Rebooting without testing**

Validate the configuration and test it using `mount -a` before rebooting.

# 🗁 Best Practices for /etc/fstab

* Back up `/etc/fstab` before modifying it.
* Prefer filesystem UUIDs over unstable device names.
* Verify filesystem types before creating entries.
* Ensure mount-point directories exist.
* Use appropriate mount options.
* Use `nofail` only for genuinely optional storage.
* Avoid exposing passwords in plain-text mount options.
* Validate changes with `findmnt --verify`.
* Test entries using `mount -a`.
* Check actual mount results with `findmnt`.
* Understand how required mounts affect system startup.
* Keep a recovery method available before changing boot-critical entries.

# 🗁 Practical Exercises

**Exercise: Inspect the current fstab**

```bash
cat /etc/fstab
```

Identify all six fields in each active entry.

**Exercise: Find filesystem identifiers**

```bash
lsblk -f
sudo blkid
```

Compare filesystem UUIDs with device names.

**Exercise: Create a test mount point**

```bash
sudo mkdir -p /mnt/lab
```

**Exercise: Configure a persistent test mount**

Use a dedicated test partition that is not required for system startup.

Back up the configuration:

```bash
sudo cp -a /etc/fstab /etc/fstab.backup
```

Find its UUID:

```bash
sudo blkid /dev/sdb1
```

Add an entry using the actual UUID:

```fstab
UUID=YOUR-UUID /mnt/lab ext4 defaults,nofail 0 2
```

Validate:

```bash
sudo findmnt --verify --verbose
```

Apply:

```bash
sudo systemctl daemon-reload
sudo mount /mnt/lab
```

Verify:

```bash
findmnt /mnt/lab
```

**Exercise: Test automatic mounting**

Unmount the test filesystem:

```bash
sudo umount /mnt/lab
```

Mount configured entries:

```bash
sudo mount -a
```

Verify that `/mnt/lab` is mounted again:

```bash
findmnt /mnt/lab
```

**Exercise: Test noauto**

Temporarily change the test entry's options to:

```fstab
defaults,noauto,nofail
```

Run:

```bash
sudo mount -a
```

Observe that the filesystem is not automatically mounted.

Mount it manually:

```bash
sudo mount /mnt/lab
```

**Exercise: Restore the original configuration**

Remove the test entry or restore the original file:

```bash
sudo cp -a /etc/fstab.backup /etc/fstab
```

Validate the restored configuration:

```bash
sudo findmnt --verify --verbose
```

# 🗁 Knowledge Check

1. What is the purpose of `/etc/fstab`?
2. How many fields does a standard fstab entry contain?
3. What does the first field identify?
4. What is the purpose of the mount-point field?
5. Why are UUIDs commonly preferred over device paths?
6. What is the difference between UUID and PARTUUID?
7. What does the filesystem-type field specify?
8. What does the `defaults` option mean?
9. What is the purpose of the `nofail` option?
10. What does `noauto` do?
11. What is the purpose of the fifth field?
12. What does the sixth field control?
13. Why is the root filesystem commonly assigned pass value `1`?
14. What does `mount -a` do?
15. Why should `/etc/fstab` be backed up before editing?
16. What does `findmnt --verify` help identify?
17. Why should systemd be reloaded after editing fstab?
18. How can an invalid fstab entry affect booting?
19. How can an administrator recover from a broken fstab configuration?
20. Why should persistent mount configuration be tested before rebooting?

# 🗁 Key Takeaways

* `/etc/fstab` defines persistent filesystem mount configuration.
* Each standard entry contains six fields.
* UUIDs provide stable filesystem identification.
* Mount points determine where filesystems appear in the directory hierarchy.
* Mount options control filesystem access and behavior.
* The dump field is associated with legacy backup scheduling.
* The pass field controls applicable boot-time filesystem-check ordering.
* `mount -a` applies eligible fstab entries.
* `findmnt --verify` helps validate mount configuration.
* Systemd integrates fstab entries into mount-unit management.
* `nofail` is useful for optional storage, while `noauto` prevents normal automatic mounting.
* Backups and pre-reboot validation help prevent storage-related boot failures.
