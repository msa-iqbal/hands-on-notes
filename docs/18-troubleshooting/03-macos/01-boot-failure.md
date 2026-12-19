# macOS Boot Failure Troubleshooting

A macOS boot failure occurs when a Mac cannot complete its startup process and reach the login window or desktop.

Depending on the underlying problem, the Mac may:

* Remain stuck on the Apple logo or progress bar.
* Display a black or blank screen.
* Show a flashing folder with a question mark.
* Restart repeatedly during startup.
* Display a prohibitory symbol.
* Enter macOS Recovery instead of starting normally.
* Freeze during startup or shut down unexpectedly.

Boot failures can result from corrupted system files, disk errors, failed macOS updates, incompatible startup software, firmware problems, hardware faults, or insufficient storage.

The troubleshooting process should begin with identifying the exact startup symptom and protecting user data before attempting repairs.

# 🗁 Common Boot Failure Symptoms

### 🖆 Apple Logo with a Stuck Progress Bar

The Mac displays the Apple logo and a progress bar but does not finish starting.

Possible causes:

* Interrupted macOS update.
* Corrupted system files.
* APFS filesystem problems.
* Incompatible kernel extensions or system extensions.
* Startup services failing to initialize.
* Hardware problems.

### 🖆 Flashing Folder with a Question Mark

A flashing folder containing a question mark indicates that the Mac cannot find a valid startup disk or operating system.

Possible causes:

* Startup disk is not detected.
* macOS installation is missing or corrupted.
* Internal storage failure.
* Incorrect startup disk selection.
* Damaged APFS container or volume structure.

### 🖆 Prohibitory Symbol

A circle with a line through it indicates that the Mac found a startup operating system but cannot use it to start the computer.

Possible causes:

* An incompatible macOS installation.
* A damaged operating system.
* A startup volume that cannot be used by the Mac.
* An unsupported system configuration.

### 🖆 Black or Blank Screen

The Mac powers on but displays no visible startup interface.

Possible causes:

* Display or graphics problems.
* Firmware or startup failure.
* Power-related problems.
* External display configuration issues.
* Hardware failure.

### 🖆 Repeated Restart or Startup Loop

The Mac repeatedly restarts before reaching the login window.

Possible causes:

* Failed macOS updates.
* Corrupted system components.
* Incompatible startup items.
* Kernel panic.
* Hardware instability.

# 🗁 Initial Diagnosis

### 🖆 Identify the Mac Architecture

Before troubleshooting, determine whether the Mac uses Apple silicon or an Intel processor. Startup procedures and available recovery options differ.

To identify the architecture when macOS is accessible:

```bash
uname -m
```

Typical results:

| Output | Architecture |
|---|---|
| `arm64` | Apple silicon |
| `x86_64` | Intel |

You can also check the model through:

```bash
system_profiler SPHardwareDataType
```

### 🖆 Check Basic Power and Peripheral Connections

Before attempting recovery:

1. Verify that the power adapter and cable are connected properly.
2. Confirm that the electrical outlet works.
3. Disconnect unnecessary USB devices, external drives, docks, hubs, and accessories.
4. Disconnect external displays temporarily.
5. If using an external keyboard, verify that it is connected and working.
6. Allow the Mac to cool down if it has become unusually hot.

For a MacBook, connect its charger and allow sufficient time for the battery to charge.

Avoid repeatedly forcing the Mac to restart if it is visibly performing an update or firmware operation.

### 🖆 Perform a Normal Restart

If the Mac is responsive, use the Apple menu:

**Apple menu → Restart**

If the Mac is completely frozen, press and hold the power button until it shuts down. Wait briefly, then turn it on again.

On Apple silicon Macs, the power button is also used to enter startup options.

# 🗁 Start macOS in Safe Mode

Safe Mode starts macOS with a limited set of startup components and performs certain startup checks. It helps identify problems caused by software, extensions, caches, and login-related components.

### 🖆 Safe Mode on Apple Silicon

1. Shut down the Mac completely.
2. Press and hold the power button.
3. Continue holding until the startup options screen appears.
4. Select the startup disk.
5. Hold the `Shift` key.
6. Click **Continue in Safe Mode**.
7. Release the key when appropriate and wait for macOS to start.

### 🖆 Safe Mode on Intel Macs

1. Shut down the Mac.
2. Turn it on.
3. Immediately press and hold the `Shift` key.
4. Continue holding until the login window appears.
5. Release the key and sign in.

Some Intel Macs may ask you to sign in more than once.

### 🖆 Verify Safe Mode

If macOS starts successfully, verify the boot mode:

```bash
system_profiler SPSoftwareDataType
```

Check the reported system software information for the boot mode.

You can also inspect the boot arguments:

```bash
nvram boot-args
```

Safe Mode behavior and reported values can vary by macOS version.

### 🖆 Troubleshoot After Safe Mode Starts

If the Mac starts in Safe Mode:

1. Back up important files.
2. Check available storage.
3. Review recently installed applications.
4. Remove or update incompatible third-party software.
5. Review login items.
6. Check system extensions and background services.
7. Restart normally and test again.

Safe Mode is a diagnostic environment, not a permanent repair.

# 🗁 Start macOS Recovery

macOS Recovery provides tools for repairing startup disks, reinstalling macOS, restoring backups, and accessing other recovery utilities.

### 🖆 Enter Recovery on Apple Silicon

1. Shut down the Mac.
2. Press and hold the power button.
3. Wait until the startup options screen appears.
4. Select **Options**.
5. Click **Continue**.
6. Authenticate if requested.

### 🖆 Enter Recovery on Intel Macs

1. Shut down the Mac.
2. Turn it on.
3. Immediately press and hold `Command (⌘) + R`.
4. Continue holding until the Apple logo or Recovery interface appears.
5. Release the keys when Recovery starts.

Depending on the Intel Mac and available firmware, other recovery shortcuts may provide additional recovery options.

### 🖆 Recovery Utilities

The macOS Recovery environment may provide:

| Utility | Purpose |
|---|---|
| Disk Utility | Inspect and repair storage volumes |
| Reinstall macOS | Reinstall the operating system |
| Time Machine System Restore | Restore from a Time Machine backup |
| Terminal | Perform command-line diagnostics |
| Startup Security Utility | Configure supported startup security settings on certain Intel Macs |

The available utilities depend on the Mac architecture and macOS version.

# 🗁 Inspect the Startup Disk

A missing or damaged startup disk is a common cause of boot failure.

### 🖆 Open Disk Utility

From macOS Recovery:

1. Select **Disk Utility**.
2. Click **View**.
3. Select **Show All Devices**.
4. Inspect the physical storage device, APFS container, and volumes.
5. Check whether the expected macOS startup volume is visible.

A typical APFS installation may contain:

* Physical storage device.
* APFS container.
* System volume.
* Data volume.
* Preboot volume.
* Recovery volume.
* VM volume.

The exact volume structure varies by macOS version.

### 🖆 Check Disk Information

Select the relevant disk or volume and inspect:

* Device availability.
* Filesystem format.
* Capacity.
* Used and available space.
* Mount status.
* SMART status, where supported.

If the physical storage device is missing entirely, the problem may involve hardware, firmware, or storage connectivity rather than the macOS installation itself.

### 🖆 Run First Aid

In Disk Utility:

1. Select **View → Show All Devices**.
2. Select the relevant volumes.
3. Click **First Aid**.
4. Run First Aid on the available volumes.
5. Continue with the APFS container and physical device where appropriate.
6. Review the results.

For an APFS startup disk, inspect and repair the relevant volumes and container in the order recommended by Disk Utility.

First Aid may repair certain filesystem problems, but it cannot guarantee recovery from physical storage failure.

If the disk reports serious errors or disappears intermittently, prioritize data recovery and hardware diagnosis.

# 🗁 Use Terminal for Startup Diagnostics

Terminal is available from macOS Recovery through **Utilities → Terminal**.

### 🖆 List Disks and Volumes

```bash
diskutil list
```

Displays detected physical disks, APFS containers, partitions, and volumes.

Inspect APFS containers:

```bash
diskutil apfs list
```

### 🖆 Check Mounted Volumes

```bash
mount
```

Displays currently mounted filesystems.

Check available disk space:

```bash
df -h
```

### 🖆 Inspect Startup Disk Information

```bash
diskutil info /
```

This command reports information about the currently mounted root filesystem. In Recovery, `/` normally refers to the Recovery environment rather than the installed macOS system.

To inspect a particular startup volume, identify its disk identifier first:

```bash
diskutil info diskXsY
```

Replace `diskXsY` with the actual identifier shown by `diskutil list`.

### 🖆 Inspect System Information

When the installed macOS system is running, collect basic operating system information:

```bash
sw_vers
```

Inspect hardware information:

```bash
system_profiler SPHardwareDataType
```

Inspect recent system log messages:

```bash
log show --last 1h --style compact
```

These commands help with diagnosis, but their output must be interpreted in the context of the actual startup environment.

# 🗁 Troubleshoot macOS Update-Related Boot Failures

An interrupted or unsuccessful macOS update can prevent normal startup.

### 🖆 Common Causes

* Loss of power during an update.
* Insufficient storage space.
* Corrupted update files.
* Incompatible software or system extensions.
* Storage errors during installation.
* An update that did not complete successfully.

### 🖆 Recommended Procedure

1. Connect the Mac to a reliable power source.
2. Disconnect unnecessary peripherals.
3. Allow an apparently active update to finish before interrupting it.
4. If startup remains unsuccessful, enter macOS Recovery.
5. Open Disk Utility and inspect the startup disk.
6. Run First Aid if appropriate.
7. If the disk is healthy and the system remains unusable, consider reinstalling macOS.

A macOS reinstall through Recovery is designed to reinstall the operating system while generally preserving user data. However, data preservation is not guaranteed in every failure scenario. Back up or recover important files before proceeding whenever possible.

# 🗁 Check Available Storage

Insufficient free storage can interfere with macOS updates and normal system operations.

If macOS starts in Safe Mode or another usable environment:

```bash
df -h
```

To inspect APFS volume usage:

```bash
diskutil apfs list
```

Recommended actions:

* Remove unnecessary downloads and temporary files.
* Empty the Trash after reviewing its contents.
* Remove unused applications.
* Move large personal files to external storage.
* Review large media and backup files.
* Keep sufficient free space for macOS updates and system operations.

Do not manually delete unknown files from system directories to recover space.

# 🗁 Review Startup Items and System Extensions

Third-party software can interfere with startup, especially after macOS updates.

If Safe Mode works but normal startup fails, review recently installed applications and background services.

### 🖆 Review Login Items

Open:

**System Settings → General → Login Items & Extensions**

Review:

* Applications configured to open at login.
* Background services.
* Third-party extensions.

Disable or remove only items that are unnecessary or known to cause problems.

### 🖆 Review System Extensions

System extensions are used by some security products, VPN applications, endpoint protection tools, and device utilities.

Inspect available system extensions:

```bash
systemextensionsctl list
```

This command is available when the installed macOS environment is running and may require appropriate permissions.

Do not remove system extensions indiscriminately. Identify the application that installed each extension and use its supported uninstallation procedure.

# 🗁 Reset NVRAM on Intel Macs

NVRAM stores certain settings used by Intel-based Macs, including startup-related information.

If an Intel Mac has problems involving startup disk selection or certain hardware settings, an NVRAM reset may help.

### 🖆 Reset Procedure

1. Shut down the Mac.
2. Turn it on.
3. Immediately press and hold:

```text
Option + Command + P + R
```

1. Keep holding the keys for approximately 20 seconds.
2. Release the keys and allow the Mac to continue starting.

The exact behavior can vary by Intel Mac model.

Apple silicon Macs manage startup configuration differently. Do not apply Intel NVRAM-reset instructions to Apple silicon systems.

# 🗁 Check Startup Security Settings

Startup security configuration can affect whether a Mac can boot from a particular operating system or external startup device.

### 🖆 Apple Silicon

Apple silicon Macs use startup security policies managed through startup options and Recovery.

For supported configuration changes:

1. Shut down the Mac.
2. Press and hold the power button until startup options appear.
3. Select **Options**.
4. Open the available startup security configuration utility where supported.
5. Review the security policy associated with the startup volume.

### 🖆 Intel Macs with a T2 Security Chip

Some Intel Macs include the Apple T2 Security Chip and provide Startup Security Utility in macOS Recovery.

The utility may allow configuration of:

* Secure Boot.
* External boot permissions.

Do not weaken startup security settings unless a specific, understood requirement makes it necessary.

# 🗁 Reinstall macOS

If the startup disk is detected and appears healthy, but macOS still cannot start, reinstalling macOS may resolve damaged operating system components.

### 🖆 Reinstallation Procedure

1. Back up important data or recover accessible files.
2. Connect the Mac to a reliable power source.
3. Enter macOS Recovery.
4. Select **Reinstall macOS**.
5. Follow the installation instructions.
6. Select the existing macOS startup volume when prompted.
7. Allow the installation to complete.

Do not erase the startup disk as part of an ordinary reinstall unless a clean installation is explicitly required and a verified backup exists.

### 🖆 If Reinstallation Fails

Check:

* Internet connectivity.
* Available storage.
* Disk Utility First Aid results.
* Compatibility between the Mac model and the selected macOS version.
* Date and time configuration where relevant.
* Installation error messages.

If Recovery cannot complete the installation, investigate storage, firmware, and hardware problems before repeatedly attempting the same procedure.

# 🗁 Use Apple Diagnostics

Apple Diagnostics helps identify certain hardware problems.

### 🖆 Apple Silicon Macs

1. Shut down the Mac.
2. Disconnect unnecessary external devices.
3. Press and hold the power button until startup options appear.
4. Release the power button.
5. Press and hold `Command (⌘) + D`.
6. Follow the diagnostic instructions.

### 🖆 Intel Macs

1. Shut down the Mac.
2. Turn it on.
3. Immediately press and hold `D`.
4. Release the key when the diagnostic process starts.
5. Follow the instructions.

On some Intel models, `Option + D` may be used to start diagnostics over the internet.

Record any reference codes displayed by Apple Diagnostics. These codes can help identify hardware faults during further service.

# 🗁 Restore from a Time Machine Backup

If macOS cannot be repaired and a valid backup is available, restoring from Time Machine may recover the system and user data.

### 🖆 Recovery Procedure

1. Enter macOS Recovery.
2. Connect the backup drive or ensure the network backup destination is accessible.
3. Select **Restore from Time Machine** where available.
4. Choose the appropriate backup source.
5. Select a suitable backup date.
6. Follow the restoration instructions.

Before restoring, verify that the selected backup contains the required files and that the destination disk is appropriate.

Restoration behavior and available options vary by Mac architecture and macOS version.

# 🗁 Firmware Recovery for Apple Silicon and T2 Macs

Some startup failures are caused by firmware problems rather than ordinary macOS filesystem corruption.

Supported Apple silicon and T2-equipped Macs may require firmware recovery using another Mac.

### 🖆 Revive and Restore

Apple provides two different operations:

| Operation | Purpose |
|---|---|
| Revive | Attempts to repair firmware and Recovery components without erasing the Mac |
| Restore | Erases the Mac and returns firmware and system state to a recoverable condition |

A revive should generally be attempted before a restore when the objective is to preserve data.

These procedures require a compatible second Mac, appropriate software and cables, and the correct recovery instructions for the affected model.

A restore erases the affected Mac. Use it only when data has been backed up or data loss is acceptable.

# 🗁 Troubleshooting Decision Workflow

```mermaid
flowchart TD
    A["Mac fails to start"] --> B["Check power and disconnect peripherals"]
    B --> C["Identify startup symptom"]
    C --> D{"Can startup options or Recovery open?"}

    D -->|Yes| E["Open Disk Utility"]
    D -->|No| F["Check power, display, and hardware"]
    F --> G["Run Apple Diagnostics where available"]
    G --> H{"Hardware issue detected?"}
    H -->|Yes| I["Arrange hardware diagnosis"]
    H -->|No| J["Investigate firmware or startup failure"]

    E --> K{"Startup disk detected?"}
    K -->|No| I
    K -->|Yes| L["Run First Aid"]
    L --> M{"Disk repair successful?"}
    M -->|No| N["Prioritize data recovery and storage diagnosis"]
    M -->|Yes| O["Try Safe Mode"]

    O --> P{"Safe Mode starts?"}
    P -->|Yes| Q["Review startup items and third-party software"]
    P -->|No| R["Back up or recover data"]
    Q --> S{"Normal startup works?"}
    S -->|Yes| T["Monitor and verify stability"]
    S -->|No| R

    R --> U["Reinstall macOS or restore backup"]
    U --> V{"Startup successful?"}
    V -->|Yes| T
    V -->|No| W["Investigate firmware and hardware"]
```

# 🗁 Common Mistakes to Avoid

* Repeatedly forcing shutdown while macOS is actively installing an update.
* Erasing the startup disk before checking whether important data can be recovered.
* Assuming a missing startup volume always means macOS is corrupted.
* Running destructive disk commands without verifying the target device.
* Applying Intel startup key combinations to Apple silicon Macs.
* Resetting settings without understanding their effect.
* Disabling security features without a specific requirement.
* Deleting system files or extensions manually.
* Reinstalling macOS before checking storage health.
* Treating a successful Safe Mode boot as proof that all hardware is healthy.

# 🗁 Preventive Maintenance

To reduce the risk of future startup failures:

* Keep macOS updated through supported update channels.
* Maintain adequate free storage.
* Use a reliable power source during system updates.
* Maintain regular Time Machine or other verified backups.
* Install applications from trusted sources.
* Keep third-party system extensions and drivers compatible with the installed macOS version.
* Avoid interrupting firmware updates.
* Investigate repeated kernel panics and unexpected restarts.
* Check storage health when unusual disk errors occur.
* Keep recovery and account information accessible.

# 🗁 Quick Reference Commands

| Purpose | Command |
|---|---|
| Identify macOS version | `sw_vers` |
| Identify hardware | `system_profiler SPHardwareDataType` |
| List disks | `diskutil list` |
| Inspect APFS containers | `diskutil apfs list` |
| Inspect a disk | `diskutil info diskXsY` |
| Show mounted filesystems | `mount` |
| Check disk space | `df -h` |
| List system extensions | `systemextensionsctl list` |
| Display recent logs | `log show --last 1h --style compact` |

Replace example disk identifiers with the actual identifiers reported by the system.

# 🗁 Final Checklist

* [ ] Identified the Mac architecture.
* [ ] Checked power and peripheral connections.
* [ ] Recorded the exact startup symptom.
* [ ] Attempted Safe Mode where appropriate.
* [ ] Entered macOS Recovery where possible.
* [ ] Checked whether the startup disk is detected.
* [ ] Inspected APFS volumes and containers.
* [ ] Ran Disk Utility First Aid where appropriate.
* [ ] Protected important data before destructive operations.
* [ ] Reviewed startup items and system extensions.
* [ ] Considered macOS reinstallation or Time Machine restoration.
* [ ] Ran Apple Diagnostics when hardware failure was suspected.
* [ ] Recorded diagnostic results and error codes.
* [ ] Verified that normal startup works after repair.

A successful repair should be followed by a normal restart, login verification, storage checks, and confirmation that essential applications and user data remain accessible.
