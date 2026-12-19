# macOS Disk Not Detected Troubleshooting

A disk-not-detected problem occurs when macOS cannot identify, access, mount, or display an internal or external storage device.

The problem may affect:

* Internal SSDs.
* External USB hard drives.
* External SSDs.
* USB flash drives.
* Thunderbolt storage devices.
* SD cards and card readers.
* Network-attached storage.
* Disk images and mounted volumes.

A disk can be detected by the hardware but not appear in Finder because its volume is not mounted. It can also appear in Disk Utility but fail to mount because of filesystem corruption, encryption, unsupported formats, or hardware problems.

The first priority is to determine whether the device is physically detected. Avoid initializing, erasing, formatting, or repairing a disk before considering whether it contains important data.

# 🗁 Understand macOS Storage Architecture

### 🖆 Physical Disk, Container, and Volume

Modern macOS storage commonly uses APFS, which organizes storage into physical devices, containers, and volumes.

* **Physical device:** The underlying SSD or storage hardware.
* **APFS container:** A storage pool that manages available space.
* **APFS volume:** A logical filesystem within the container.
* **Mount point:** The directory where macOS makes a filesystem accessible.

A single physical disk may contain multiple APFS volumes.

```mermaid
flowchart TD
    A["Physical SSD"] --> B["Partition or APFS Container"]
    B --> C["APFS Volume: System"]
    B --> D["APFS Volume: Data"]
    B --> E["APFS Volume: Recovery"]
    C --> F["Mounted Filesystem"]
    D --> G["Mounted Filesystem"]
```

If the physical disk is detected but an APFS volume is missing, the problem may be at the container or volume level rather than the hardware level.

### 🖆 Disk Detection Versus Volume Mounting

These are different operations:

| Stage | Meaning | Possible symptom |
|---|---|---|
| Hardware detection | macOS identifies the storage device | Device absent from Disk Utility |
| Partition recognition | macOS reads the partition structure | Physical disk appears, partitions do not |
| Filesystem recognition | macOS recognizes the filesystem | Partition appears but cannot be mounted |
| Volume mounting | macOS attaches the filesystem to a mount point | Volume absent from Finder |
| Application access | Applications can read or write the mounted volume | Permission or application error |

Identifying the failed stage helps avoid unnecessary repair operations.

# 🗁 Initial Diagnosis

### 🖆 Check Finder Settings

An external disk may be detected and mounted but hidden from Finder.

1. Open Finder.
2. Select **Finder → Settings**.
3. Open the **General** tab.
4. Under **Show these items on the desktop**, enable External disks if required.
5. Open the **Sidebar** tab.
6. Enable External disks under Locations if required.

Check whether the volume appears in Finder's sidebar or on the desktop.

### 🖆 Open Disk Utility

1. Open **Applications → Utilities → Disk Utility**.
2. Select **View → Show All Devices**.
3. Inspect the sidebar.
4. Look for the physical disk, partitions, APFS containers, and volumes.
5. Check whether the affected volume is mounted.

The Show All Devices option is important because the default view may hide physical devices and container relationships.

### 🖆 Interpret Disk Utility Results

| Disk Utility result | Likely situation |
|---|---|
| Physical disk and volume are visible | Device is detected |
| Physical disk visible, volume greyed out | Volume may be unmounted |
| Physical disk visible, no expected partition | Partition map or storage issue |
| APFS container visible, volume missing | APFS structure or volume issue |
| Device appears intermittently | Cable, port, power, enclosure, or hardware problem |
| No device appears | Connection, controller, hardware, or firmware problem |
| Disk appears as uninitialized | Partition information may be missing or unreadable |

Do not click Erase or Initialize merely because macOS reports that a disk is unreadable.

### 🖆 Check Connected Devices

List disks recognized by macOS:

```bash
diskutil list
```

Show physical and logical storage devices:

```bash
diskutil list physical
```

Inspect disk-related hardware information:

```bash
system_profiler SPUSBDataType
```

For Thunderbolt devices:

```bash
system_profiler SPThunderboltDataType
```

These commands help distinguish a USB or Thunderbolt connection problem from a filesystem problem.

# 🗁 Troubleshoot External Storage Devices

### 🖆 Check the Physical Connection

For external storage devices:

1. Disconnect the drive safely if it is mounted.
2. Inspect the USB or Thunderbolt cable.
3. Check the connector for damage or debris.
4. Reconnect the drive securely.
5. Try another compatible port.
6. Try another known-good cable.
7. Avoid unpowered hubs during diagnosis.
8. Check whether the enclosure requires an external power supply.

A drive that repeatedly disconnects may have an unstable cable, insufficient power, enclosure failure, or failing storage hardware.

### 🖆 Test Another Computer

Connect the drive to another compatible computer.

Possible results:

* Works on another computer: investigate the original Mac's ports, software, and configuration.
* Fails on multiple computers: investigate the drive, enclosure, cable, and power supply.
* Appears intermittently: suspect a physical connection or hardware fault.

If the drive contains important data, avoid repeated power cycling when it makes unusual noises, disconnects frequently, or shows signs of physical failure.

### 🖆 Check USB Device Detection

Run:

```bash
system_profiler SPUSBDataType
```

Look for the external device and its reported information.

If the device is missing:

* Try another USB port.
* Remove the hub and connect directly.
* Test another cable.
* Verify that the device receives sufficient power.
* Test with another compatible computer.

If the device appears in USB information but not in `diskutil list`, investigate the enclosure, storage controller, device compatibility, and macOS storage recognition.

### 🖆 Check Thunderbolt Detection

Run:

```bash
system_profiler SPThunderboltDataType
```

Check:

* Whether the device is listed.
* Whether the connection is established.
* Whether the cable supports the required Thunderbolt standard.
* Whether the enclosure requires additional power.
* Whether the device requires a compatible driver or firmware.

A USB-C connector does not automatically mean a device supports Thunderbolt. Confirm the actual interface requirements.

# 🗁 Mount an Unmounted Volume

If Disk Utility or `diskutil list` shows the volume but it is not mounted, mounting may restore access.

### 🖆 Mount Through Disk Utility

1. Open Disk Utility.
2. Select **View → Show All Devices**.
3. Select the affected volume.
4. Click **Mount** in the toolbar.
5. Check whether it appears in Finder.

If mounting fails, note the exact error message before attempting repairs.

### 🖆 Mount Through Terminal

List available disks:

```bash
diskutil list
```

Identify the correct volume identifier, such as `disk4s1`.

Inspect it:

```bash
diskutil info /dev/disk4s1
```

Mount the volume:

```bash
diskutil mount /dev/disk4s1
```

For an APFS container, inspect its structure and identify the correct volume before mounting it.

Do not assume disk identifiers remain constant after reconnecting devices or restarting the Mac.

### 🖆 Mount All Volumes

```bash
diskutil mountDisk /dev/disk4
```

This attempts to mount mountable volumes on the specified disk.

Use the correct physical disk identifier. This command does not repair damaged filesystems or override unsupported formats and security restrictions.

# 🗁 Troubleshoot APFS Problems

### 🖆 Inspect APFS Containers

List APFS containers and volumes:

```bash
diskutil apfs list
```

This displays information about:

* APFS containers.
* Physical stores.
* APFS volumes.
* Volume roles.
* Capacity and available space.
* Encryption state.

### 🖆 Verify the APFS Volume

Identify the affected APFS volume and inspect it:

```bash
diskutil info /dev/disk4s1
```

Use the actual identifier returned by `diskutil list`.

### 🖆 Mount an APFS Volume

```bash
diskutil mount /dev/disk4s1
```

If the volume is encrypted, macOS may require an authorized password or recovery key before it can be mounted.

### 🖆 Check APFS Encryption

Inspect the volume information:

```bash
diskutil info /dev/disk4s1
```

Review the encryption and locked-state information where available.

For an encrypted volume, use Disk Utility or the appropriate macOS unlocking workflow. Do not erase or recreate the volume to bypass an encryption prompt.

# 🗁 Troubleshoot FileVault and Encrypted Volumes

An encrypted disk may be detected but remain inaccessible until it is unlocked.

### 🖆 Check FileVault Status

```bash
fdesetup status
```

This reports the FileVault status of the startup disk.

FileVault protects the Mac's startup volume. External encrypted APFS volumes may use separate encryption credentials.

### 🖆 Unlock an APFS Volume

For an encrypted APFS volume, use the supported Disk Utility unlock option or the `diskutil apfs unlockVolume` command.

Example:

```bash
diskutil apfs unlockVolume /dev/disk4s1
```

macOS may prompt for the required passphrase.

The identifier must refer to the correct encrypted volume. Confirm it before running the command.

### 🖆 Check Encryption Recovery Information

Depending on how the volume was encrypted, recovery may require:

* The volume password.
* An authorized user password.
* A recovery key.
* Organization-managed recovery information.

Without valid credentials, the encrypted data cannot be accessed through ordinary mounting operations.

# 🗁 Troubleshoot Unsupported Filesystems

macOS supports several filesystems, but not all filesystems offer native read/write support.

| Filesystem | macOS support |
|---|---|
| APFS | Native support |
| Mac OS Extended (HFS+) | Native support |
| exFAT | Native read/write support |
| FAT32 | Native read/write support, with filesystem limitations |
| NTFS | Generally read-only native support |
| ext4 | No native general-purpose read/write support |

### 🖆 Check the Filesystem Type

```bash
diskutil info /dev/disk4s1
```

Look for the filesystem type and volume format.

### 🖆 NTFS Volumes

An NTFS drive may appear in Disk Utility but not allow normal write operations.

Possible approaches:

* Use the drive in read-only mode to copy important data.
* Use a trusted, compatible NTFS driver when write access is required.
* Connect the drive to a Windows system for filesystem maintenance.
* Back up the data and reformat to exFAT if cross-platform read/write compatibility is required.

Do not format an NTFS volume before confirming that all required data has been backed up.

### 🖆 Linux Filesystems

For ext4 or other Linux-specific filesystems, use a compatible Linux system or a trusted, compatible third-party solution.

Do not assume that an unsupported filesystem is corrupted merely because macOS cannot mount it.

# 🗁 Repair Filesystem Errors

Filesystem errors may prevent a volume from mounting even when the physical device is detected.

### 🖆 Run First Aid in Disk Utility

1. Open Disk Utility.
2. Select **View → Show All Devices**.
3. Select the affected volume.
4. Click **First Aid**.
5. Review the result.
6. If appropriate, repeat First Aid on the associated APFS container and physical device.

First Aid checks and attempts to repair supported filesystem and disk structures.

If the disk contains important data and may be failing, prioritize data recovery or a backup before attempting repairs.

### 🖆 Use First Aid from macOS Recovery

For startup disk problems:

1. Shut down the Mac.
2. Start macOS Recovery.
3. Open Disk Utility.
4. Select **View → Show All Devices**.
5. Run First Aid on the appropriate volumes and containers.
6. Follow the results.

macOS Recovery can be useful when the startup volume cannot be fully checked while the operating system is running.

### 🖆 Use Terminal Verification

For supported filesystems, `diskutil verifyVolume` can check a volume.

Example:

```bash
diskutil verifyVolume /dev/disk4s1
```

Use the correct volume identifier.

For APFS and other filesystems, follow the repair guidance provided by Disk Utility and macOS. Avoid using unrelated filesystem repair utilities against a volume they do not support.

# 🗁 Check Disk Health and Hardware Problems

### 🖆 Inspect Disk Information

```bash
diskutil info /dev/disk4
```

Review available information such as:

* Device identifier.
* Device location.
* Protocol.
* Internal or external status.
* Media name.
* Read-only state.
* Device and volume characteristics.

### 🖆 Check SMART Information

Some storage devices expose SMART health information.

```bash
diskutil info /dev/disk4 | grep -i smart
```

SMART reporting depends on the device, interface, enclosure, and controller. Some USB enclosures do not expose this information to macOS.

A SMART status of Verified does not guarantee that a disk is healthy or that data is safe.

### 🖆 Check for I/O Errors

Inspect recent logs:

```bash
log show --last 30m --style compact --predicate 'eventMessage CONTAINS[c] "I/O error"'
```

Look for repeated storage-related errors around the time the device disconnects or fails to mount.

Possible causes include:

* Failing storage media.
* Faulty USB or Thunderbolt cable.
* Defective enclosure.
* Unstable power supply.
* Storage controller problems.
* Filesystem corruption.

### 🖆 Apple Diagnostics

Apple Diagnostics can help identify certain internal hardware problems.

For Apple silicon:

1. Shut down the Mac.
2. Press and hold the power button until startup options appear.
3. Release the button.
4. Press and hold Command-D.

For Intel Macs:

1. Shut down the Mac.
2. Turn it on and immediately hold the D key.
3. Release it when diagnostics begins.

Follow the on-screen instructions.

Apple Diagnostics does not replace filesystem inspection or professional data recovery.

# 🗁 Troubleshoot Internal SSD Not Detected

An internal SSD that does not appear in Disk Utility may indicate a serious storage, controller, firmware, or logic-board problem.

### 🖆 Check Disk Utility from Recovery

1. Start macOS Recovery.
2. Open Disk Utility.
3. Select **View → Show All Devices**.
4. Inspect whether the internal physical storage device appears.

Interpret the result:

* Internal physical disk visible: investigate partitions, APFS containers, and volumes.
* Physical disk visible but volumes missing: investigate the partition map or APFS structure.
* Internal physical disk absent: investigate hardware, firmware, or controller problems.

### 🖆 Inspect Storage Through Terminal

From macOS Recovery, open Terminal and run:

```bash
diskutil list
```

Inspect APFS information:

```bash
diskutil apfs list
```

If the internal physical storage is absent from both views, repeatedly attempting filesystem repairs is unlikely to resolve the underlying problem.

### 🖆 Check Firmware and Startup Security

For Apple silicon and T2-equipped Intel Macs, firmware and startup security issues may affect the ability to start or recover the system.

Use the appropriate Apple-supported recovery procedures.

For supported Macs, a firmware revive may be considered when firmware corruption is suspected. A restore erases the Mac and should not be selected when preserving data is the priority.

If the internal SSD remains undetected, arrange hardware diagnosis through Apple or a qualified service provider.

# 🗁 Troubleshoot SD Cards and Card Readers

SD card problems may originate from the card, adapter, reader, or filesystem.

### 🖆 Check the Card and Reader

1. Remove the SD card.
2. Inspect the card and contacts.
3. Check the reader for damage.
4. Reinsert the card correctly.
5. Try another reader.
6. Test the card in another compatible device.

### 🖆 Check Disk Utility

Open Disk Utility and enable **View → Show All Devices**.

If the physical card appears but its volume does not mount, investigate the filesystem and partition structure.

### 🖆 Check the Write-Protect Switch

Some full-size SD cards and adapters have a physical lock switch.

Verify that it is in the unlocked position when writing is required.

The switch does not prevent the card from being detected, but it may prevent write operations.

# 🗁 Troubleshoot Disk Images Not Mounting

Disk images such as DMG and sparse images may fail to mount because of corruption, incomplete downloads, unsupported formats, or encryption.

### 🖆 Inspect the Disk Image

Use:

```bash
hdiutil imageinfo /path/to/image.dmg
```

### 🖆 Attach a Disk Image

```bash
hdiutil attach /path/to/image.dmg
```

If the image is encrypted, macOS may request its password.

### 🖆 Detach a Disk Image

```bash
hdiutil detach /Volumes/VolumeName
```

Replace the volume path with the actual mounted volume.

### 🖆 Verify a Disk Image

```bash
hdiutil verify /path/to/image.dmg
```

If verification fails, obtain a fresh copy from the original trusted source.

Do not disable macOS security protections simply because a disk image cannot be mounted.

# 🗁 Troubleshoot Network Storage

Network-attached storage may not appear in Finder even when the storage server is operational.

### 🖆 Connect to the Server

Open Finder and select:

**Go → Connect to Server**

Examples:

```text
smb://192.168.1.10/shared
```

```text
afp://192.168.1.10
```

SMB is the preferred modern protocol for most macOS file-sharing environments. AFP is a legacy protocol and may not be supported by newer systems or servers.

### 🖆 Check Network Connectivity

```bash
ping 192.168.1.10
```

Check DNS resolution if using a hostname:

```bash
dscacheutil -q host -a name nas.example.local
```

A successful network connection does not guarantee that the storage service is available or that the user is authorized.

### 🖆 Verify the Remote Service

Check:

* Server availability.
* SMB service status.
* Network connectivity.
* DNS resolution.
* Authentication credentials.
* Share name.
* Share permissions.
* Remote filesystem availability.

If the server is accessible but the share is missing, investigate the server's configuration rather than local disk mounting.

# 🗁 Collect Disk Diagnostic Information

When troubleshooting is unsuccessful, collect information before escalating.

### 🖆 List All Disks

```bash
diskutil list
```

### 🖆 Inspect a Specific Device

```bash
diskutil info /dev/disk4
```

### 🖆 List APFS Containers and Volumes

```bash
diskutil apfs list
```

### 🖆 Inspect USB Devices

```bash
system_profiler SPUSBDataType
```

### 🖆 Inspect Thunderbolt Devices

```bash
system_profiler SPThunderboltDataType
```

### 🖆 Inspect Recent Storage Errors

```bash
log show --last 30m --style compact --predicate 'eventMessage CONTAINS[c] "disk"'
```

### 🖆 Record Diagnostic Details

Document:

* Mac model and macOS version.
* Internal or external device.
* Manufacturer and model.
* Connection type.
* Filesystem type.
* Disk identifier.
* Whether the device appears in Disk Utility.
* Whether the volume is mounted.
* Exact error message.
* Whether the device works on another computer.
* Whether unusual noises or repeated disconnections occur.
* Whether important data is backed up.

Remove sensitive volume names, usernames, serial numbers, and other private information before sharing diagnostic output publicly.

# 🗁 Common Mistakes to Avoid

* Clicking Erase when a disk is not recognized.
* Initializing a disk containing important data.
* Assuming a detected physical disk has a mounted volume.
* Running filesystem repair before considering hardware failure.
* Repeatedly reconnecting a failing drive.
* Using an incorrect disk identifier.
* Running repair commands against the wrong partition.
* Assuming every filesystem supports native macOS read/write access.
* Treating an encrypted volume as corrupted because it is locked.
* Assuming SMART status guarantees disk health.
* Using unsupported third-party filesystem tools.
* Ignoring cable, power, and enclosure problems.
* Restoring firmware or reinstalling macOS before considering data preservation.

# 🗁 Troubleshooting Decision Workflow

```mermaid
flowchart TD
    A["Disk or volume not visible"] --> B["Check Finder and Disk Utility"]
    B --> C{"Physical device detected?"}

    C -->|No| D["Check cable, port, power, and enclosure"]
    D --> E["Test another computer"]
    E --> F{"Detected elsewhere?"}
    F -->|Yes| G["Investigate Mac connection or system issue"]
    F -->|No| H["Investigate device or hardware failure"]

    C -->|Yes| I{"Volume visible?"}
    I -->|No| J["Inspect partition map and APFS structure"]
    I -->|Yes| K{"Volume mounted?"}

    K -->|Yes| L["Check Finder visibility and access permissions"]
    K -->|No| M["Check encryption and filesystem support"]

    M --> N{"Volume can be mounted?"}
    N -->|Yes| O["Verify data accessibility"]
    N -->|No| P["Assess filesystem errors and disk health"]

    J --> P
    G --> Q["Collect diagnostics"]
    H --> Q
    L --> Q
    O --> Q
    P --> Q
    Q --> R["Back up or escalate for data recovery"]
```

# 🗁 Preventive Maintenance

* Eject external drives before disconnecting them.
* Use reliable cables and compatible enclosures.
* Avoid unstable or underpowered USB hubs.
* Maintain adequate free storage space.
* Keep macOS updated.
* Use compatible filesystems for the intended devices.
* Maintain regular backups with Time Machine or another backup solution.
* Keep encryption recovery keys and passwords in a secure location.
* Monitor recurring I/O errors and unexpected disconnections.
* Replace unreliable cables, enclosures, and failing storage devices.
* Avoid using a potentially failing disk as the only copy of important data.
* Test backup restoration periodically.

# 🗁 Final Checklist

* [ ] Confirmed whether the disk is internal or external.
* [ ] Checked Finder visibility settings.
* [ ] Opened Disk Utility with Show All Devices enabled.
* [ ] Confirmed whether the physical device is detected.
* [ ] Inspected partitions, APFS containers, and volumes.
* [ ] Checked whether the volume is mounted.
* [ ] Tested cables, ports, power, and enclosures.
* [ ] Checked filesystem compatibility.
* [ ] Checked encryption and unlock requirements.
* [ ] Reviewed filesystem and I/O errors.
* [ ] Considered hardware health and Apple Diagnostics.
* [ ] Protected important data before repair operations.
* [ ] Avoided erase, initialize, or restore operations unless explicitly intended.
* [ ] Verified that the disk and its data are accessible.
* [ ] Documented the root cause and corrective action.

The key distinction is whether macOS cannot detect the physical device or can detect it but cannot mount its volume. Establishing that distinction first makes troubleshooting safer, faster, and more reliable.
