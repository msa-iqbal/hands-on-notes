# Windows Disk Space Full

A disk-space-full problem occurs when a Windows volume has insufficient free storage capacity for normal operating-system operations, application activity, updates, temporary files, or user data.

The issue commonly affects the system drive (usually `C:`), but other volumes can also run out of space.

When a disk becomes nearly full, Windows may experience slow performance, failed updates, application crashes, temporary-file errors, installation failures, and problems saving documents.

This guide explains how to identify storage consumption, safely reclaim disk space, investigate large files and folders, manage temporary data, and prevent recurring storage problems.

# 🗁 Objectives

* Understand Windows storage usage and disk-capacity problems.
* Identify which volume is running out of space.
* Analyze storage consumption using built-in Windows tools.
* Remove unnecessary temporary files and system files.
* Manage Windows Update cleanup and delivery optimization files.
* Identify large files and folders.
* Manage application caches and unused applications.
* Investigate disk usage through PowerShell and command-line tools.
* Configure Storage Sense.
* Prevent recurring disk-space problems.

# 🗁 Common Symptoms

| Symptom | Possible Cause |
|---|---|
| Low Disk Space notification | Insufficient free capacity |
| Windows Update fails | Not enough space for downloaded or extracted update files |
| Applications cannot install | Insufficient installation space |
| Applications crash unexpectedly | Applications cannot create required temporary files |
| Files cannot be saved | Target volume is full |
| Windows becomes slow | Storage pressure and excessive disk activity |
| Temporary files cannot be created | Insufficient free space or permissions |
| Browser downloads fail | Download destination has no available space |
| Outlook or other applications cannot update data files | Insufficient storage capacity |
| System restore points cannot be created | Insufficient allocated storage |
| Disk Cleanup reports little recoverable space | Storage is consumed by other files or protected system data |

# 🗁 Understand Disk Capacity and Free Space

Windows reports storage capacity in terms of total space, used space, and available free space.

The basic relationship is:

$$
\text{Free Space} = \text{Total Capacity} - \text{Used Space}
$$

For example, if a volume has a capacity of 500 GB and 470 GB is occupied:

$$
500 - 470 = 30 \text{ GB}
$$

The remaining free space is 30 GB.

**Inspect all volumes**

Open File Explorer:

```cmd
explorer.exe
```

Navigate to This PC and inspect the available space for each drive.

Alternatively, use PowerShell:

```powershell
Get-Volume |
    Select-Object DriveLetter, FileSystemLabel,
                  FileSystem, Size, SizeRemaining
```

Display capacity in gigabytes:

```powershell
Get-Volume |
    Where-Object DriveLetter |
    Select-Object DriveLetter,
        @{Name="TotalGB";Expression={[math]::Round($_.Size / 1GB, 2)}},
        @{Name="FreeGB";Expression={[math]::Round($_.SizeRemaining / 1GB, 2)}}
```

# 🗁 Identify the Affected Volume

Before deleting files, determine which volume is running out of space.

Common storage locations include:

| Location | Typical Contents |
|---|---|
| `C:\Windows` | Windows operating-system files |
| `C:\Windows\SoftwareDistribution` | Windows Update download and metadata cache |
| `C:\Windows\Temp` | System temporary files |
| `%TEMP%` | Current user's temporary files |
| `C:\Users` | User profiles, documents, downloads, and application data |
| `C:\Program Files` | Installed 64-bit applications |
| `C:\Program Files (x86)` | Installed 32-bit applications |
| `C:\ProgramData` | Shared application data |
| Recycle Bin | Deleted files awaiting permanent removal |
| Browser cache directories | Cached web content |
| Application data directories | Logs, caches, databases, and application files |

Do not assume that the Windows directory is responsible for all storage consumption. User profiles, application data, virtual machines, development tools, and backup files can consume considerably more space.

# 🗁 Check Storage Usage in Windows Settings

Windows provides a graphical storage-usage overview.

Open Storage settings:

```cmd
start ms-settings:storagesense
```

Alternatively:

1. Open Settings.
2. Navigate to System.
3. Select Storage.
4. Select the affected drive.

Windows categorizes storage usage into areas such as:

* Installed apps.
* Temporary files.
* System and reserved.
* Documents.
* Pictures.
* Videos.
* Other files.
* OneDrive or cloud-synchronized content, depending on configuration.

Inspect the categories to identify which areas consume the most space.

The displayed categories may take time to calculate and may not account for every file in exactly the same way as a filesystem-level scanner.

# 🗁 Use Disk Cleanup

Disk Cleanup is a built-in Windows utility that identifies selected categories of unnecessary files.

Open Disk Cleanup:

```cmd
cleanmgr
```

**Procedure**

1. Select the affected drive.
2. Wait for the calculation to finish.
3. Review the available cleanup categories.
4. Select the categories that are safe to remove.
5. Select OK.
6. Confirm the deletion.

Common categories include:

| Category | Description |
|---|---|
| Temporary Internet Files | Cached internet content |
| Temporary Files | Temporary application and system files |
| Thumbnails | Cached image and video previews |
| Recycle Bin | Deleted files awaiting permanent removal |
| DirectX Shader Cache | Re-creatable graphics shader cache |
| Delivery Optimization Files | Cached Windows update distribution files |
| Windows Error Reporting | Error-reporting files and diagnostic data |
| Previous Windows installation(s) | Previous installation files, when available |

**Clean system files**

1. Open Disk Cleanup.
2. Select the Windows drive.
3. Select Clean up system files.
4. Wait for the scan to finish.
5. Review additional categories.
6. Select the appropriate items.
7. Confirm the cleanup.

Be careful with Previous Windows installation(s). Removing these files can eliminate the ability to roll back to the previous Windows installation through the normal recovery interface.

# 🗁 Remove Temporary Files Through Windows Settings

Windows Settings provides a more accessible method for removing temporary data.

Open:

```cmd
start ms-settings:storagesense
```

Navigate to:

`Settings → System → Storage → Temporary files`

Review the categories before selecting them.

Potential cleanup categories include:

* Temporary files.
* Windows Update Cleanup.
* Delivery Optimization Files.
* Thumbnails.
* Temporary Windows installation files.
* Recycle Bin.
* Previous Windows installation(s), when available.

Do not select Downloads unless you have reviewed the files. The Downloads folder often contains user documents, installers, archives, and other important data.

# 🗁 Clean User Temporary Files

Windows applications use temporary directories to store working files.

The current user's temporary directory is commonly available through `%TEMP%`.

Open it:

```cmd
explorer.exe %TEMP%
```

**Manual cleanup**

1. Close applications that may be using temporary files.
2. Open the temporary directory.
3. Select files that are no longer needed.
4. Delete the selected files.
5. Skip files that Windows reports as currently in use.

You can also open the directory through Run:

```text
%TEMP%
```

**PowerShell inspection**

```powershell
$tempPath = $env:TEMP

Get-ChildItem -Path $tempPath -Force -ErrorAction SilentlyContinue |
    Select-Object Name, Length, LastWriteTime
```

Calculate the total size of the current user's temporary files:

```powershell
$tempPath = $env:TEMP

$files = Get-ChildItem -Path $tempPath -File -Recurse -Force `
    -ErrorAction SilentlyContinue

$totalBytes = ($files | Measure-Object -Property Length -Sum).Sum

[math]::Round($totalBytes / 1GB, 2)
```

Temporary files may be actively used by applications. Do not force-delete files that are locked or required by running processes.

# 🗁 Clean the Windows Temporary Directory

Windows also maintains a system temporary directory:

```text
C:\Windows\Temp
```

Open it using:

```cmd
explorer.exe C:\Windows\Temp
```

Inspect the contents and remove only files that are no longer in use.

Administrative permissions may be required.

PowerShell inspection:

```powershell
Get-ChildItem -Path "C:\Windows\Temp" -Force `
    -ErrorAction SilentlyContinue |
    Select-Object Name, Length, LastWriteTime
```

Avoid deleting the entire Windows directory or manually removing unfamiliar system folders.

# 🗁 Clean the Windows Update Cache

Windows Update downloads installation packages and stores temporary update data.

The download cache is commonly located at:

```text
C:\Windows\SoftwareDistribution\Download
```

A large update cache can consume considerable storage space.

**Use Windows Settings or Disk Cleanup first**

These are preferred methods for normal cleanup.

**Manual cache cleanup**

If the cache is unusually large or Windows Update is experiencing download problems, the download cache can be reset.

Open Command Prompt as Administrator.

Stop the Windows Update service:

```cmd
net stop wuauserv
```

Stop the Background Intelligent Transfer Service:

```cmd
net stop bits
```

Remove the contents of the download cache:

```cmd
del /f /s /q "%SystemRoot%\SoftwareDistribution\Download\*"
```

Restart the services:

```cmd
net start bits
net start wuauserv
```

Windows Update may need to download required files again.

Do not delete the entire `SoftwareDistribution` directory as a routine disk-cleanup operation. Resetting update metadata is a separate troubleshooting procedure and should only be performed when necessary.

# 🗁 Clean Delivery Optimization Cache

Delivery Optimization helps Windows download updates and distribute cached update content.

Its cache can occupy disk space.

Open:

`Settings → System → Storage → Temporary files`

Select Delivery Optimization Files if the category is available.

Disk Cleanup can also remove this cache.

Windows manages Delivery Optimization cache according to its configuration and storage policies. Manual deletion is generally unnecessary.

# 🗁 Empty the Recycle Bin

Deleted files normally remain in the Recycle Bin until permanently removed.

Open the Recycle Bin:

```cmd
explorer.exe shell:RecycleBinFolder
```

Review its contents before emptying it.

**Procedure**

1. Open Recycle Bin.
2. Review deleted files.
3. Restore anything that is still required.
4. Select Empty Recycle Bin.
5. Confirm the operation.

PowerShell can empty the current user's Recycle Bin:

```powershell
Clear-RecycleBin -Force
```

This permanently removes the files from the Recycle Bin. Use it only after confirming that no deleted files need to be restored.

# 🗁 Find Large Files Using File Explorer

Large files are a common reason for sudden disk-space consumption.

Potential examples include:

* ISO images.
* Virtual machine disks.
* Video recordings.
* Backup archives.
* Database backups.
* Compressed project files.
* Application installers.
* Old software distributions.

**Search for large files**

1. Open File Explorer.
2. Navigate to the affected volume.
3. Enter a size filter in the search box.

Examples:

```text
size:>1GB
```

```text
size:>500MB
```

```text
size:>100MB
```

Windows Search may take time to index or scan the selected location.

Review the results before deleting anything.

# 🗁 Find Large Files Using PowerShell

PowerShell can identify large files within a selected directory.

Example: find files larger than 1 GB in the user's Downloads directory.

```powershell
$path = "$env:USERPROFILE\Downloads"

Get-ChildItem -Path $path -File -Recurse -Force `
    -ErrorAction SilentlyContinue |
    Where-Object { $_.Length -gt 1GB } |
    Select-Object FullName,
        @{Name="SizeGB";Expression={[math]::Round($_.Length / 1GB, 2)}},
        LastWriteTime |
    Sort-Object SizeGB -Descending
```

Find the largest files in a directory:

```powershell
$path = "$env:USERPROFILE"

Get-ChildItem -Path $path -File -Recurse -Force `
    -ErrorAction SilentlyContinue |
    Sort-Object Length -Descending |
    Select-Object -First 20 FullName,
        @{Name="SizeGB";Expression={[math]::Round($_.Length / 1GB, 2)}}
```

Scanning an entire system drive can take considerable time and may produce access-denied messages for protected directories.

# 🗁 Identify Large Directories

Finding large files is useful, but storage may also be consumed by thousands of smaller files.

The following PowerShell example calculates directory sizes:

```powershell
$path = "C:\Users"

Get-ChildItem -Path $path -Directory -Force |
    ForEach-Object {
        $folder = $_

        $files = Get-ChildItem -Path $folder.FullName -File -Recurse -Force `
            -ErrorAction SilentlyContinue

        $size = ($files | Measure-Object -Property Length -Sum).Sum

        [PSCustomObject]@{
            Folder = $folder.FullName
            SizeGB = [math]::Round($size / 1GB, 2)
        }
    } |
    Sort-Object SizeGB -Descending
```

This example calculates immediate child-directory totals under `C:\Users`. It can be slow on large directories.

For large environments, use a dedicated disk-usage analyzer that can display directory sizes and filesystem allocation visually.

# 🗁 Use Windows Storage Analyzer Tools

Graphical disk-usage analyzers make it easier to identify storage hotspots.

Common tools include:

* TreeSize Free.
* WinDirStat.
* WizTree.

These tools can display:

* Directory sizes.
* Large files.
* Storage distribution.
* Folder hierarchies.
* Files consuming the largest amount of space.

Use official download sources and inspect the full file path before deleting anything.

Avoid deleting files directly from Windows system directories simply because an analyzer reports them as large.

# 🗁 Uninstall Unused Applications

Installed applications can consume significant disk space.

Open Installed Apps:

```cmd
start ms-settings:appsfeatures
```

**Procedure**

1. Open Settings.
2. Navigate to Apps.
3. Select Installed apps.
4. Sort applications by size when available.
5. Identify unused applications.
6. Uninstall applications that are no longer required.

Also inspect:

* Old development environments.
* Unused games.
* Duplicate software versions.
* Large application suites.
* Old SDKs and toolchains.
* Unused language runtimes.
* Abandoned virtual machine software.

Do not manually delete application directories from `Program Files`. Use the application's uninstaller or Windows Apps settings.

# 🗁 Clean Browser Cache

Web browsers store cached files to improve browsing performance.

Over time, browser caches may consume considerable storage.

Common browsers include:

* Microsoft Edge.
* Google Chrome.
* Mozilla Firefox.
* Brave.

Use each browser's built-in browsing-data cleanup interface.

Review the selected data categories before clearing them.

Clearing cached images and files is generally less disruptive than deleting cookies, saved passwords, browsing history, or site data.

# 🗁 Manage Cloud-Synchronized Files

Cloud synchronization clients can maintain local copies of files.

For example, OneDrive may store synchronized files locally, consuming space on the system drive.

Use Files On-Demand where supported.

**OneDrive Files On-Demand**

1. Open the OneDrive folder.
2. Right-click a synchronized file or folder.
3. Select Free up space when available.
4. Confirm that the content is no longer required as a permanently local copy.

The file remains in OneDrive and can be downloaded when needed.

Do not delete synchronized files unless you understand the synchronization behavior. Deleting a synchronized file may also delete it from the cloud and other synchronized devices.

# 🗁 Manage Windows Previous Installation Files

After a Windows feature update, Windows may retain files from the previous installation.

These files can support rollback to the previous Windows version.

They may occupy substantial storage.

Use Disk Cleanup:

```cmd
cleanmgr
```

Then:

1. Select the system drive.
2. Select Clean up system files.
3. Wait for the scan.
4. Review Previous Windows installation(s).
5. Select it only when rollback is no longer required.
6. Confirm the cleanup.

Removing previous installation files can eliminate the normal rollback option.

# 🗁 Manage System Restore Storage

System Protection uses disk space to store restore points.

Open System Protection settings:

```cmd
SystemPropertiesProtection
```

**Procedure**

1. Select the system drive.
2. Select Configure.
3. Review the current disk-space allocation.
4. Adjust the maximum usage if necessary.
5. Review available restore points.

Restore points can consume significant space on systems with limited storage.

Avoid disabling System Protection merely to reclaim space without considering the recovery requirements of the computer.

# 🗁 Manage Hibernation File

Windows uses the hibernation file to store system state for hibernation and related startup features.

The file is normally located at:

```text
C:\hiberfil.sys
```

Its size depends on Windows configuration and system memory.

Inspect hibernation configuration:

```cmd
powercfg /a
```

**Disable hibernation**

Open Command Prompt as Administrator:

```cmd
powercfg /hibernate off
```

This disables hibernation and removes the hibernation file.

Depending on the Windows configuration, this also disables Fast Startup.

**Enable hibernation again**

```cmd
powercfg /hibernate on
```

Do not disable hibernation without considering whether users rely on it or whether Fast Startup is required in the environment.

# 🗁 Manage Paging File Usage

Windows uses a paging file to support virtual memory.

The paging file is commonly located at:

```text
C:\pagefile.sys
```

Its size depends on system configuration and memory-management requirements.

Inspect virtual-memory configuration:

```cmd
SystemPropertiesAdvanced
```

Navigate to:

`Advanced → Performance Settings → Advanced → Virtual memory`

Windows normally manages paging-file size automatically.

Do not disable the paging file simply to reclaim storage. Doing so can reduce system stability, limit crash-dump capabilities, and cause memory-allocation failures.

If the system drive is small, consider a properly planned storage upgrade or a supported configuration change rather than removing essential virtual-memory support.

# 🗁 Investigate Windows Component Store Size

Windows maintains a component store under:

```text
C:\Windows\WinSxS
```

The component store contains Windows components and files needed for servicing, updates, and optional features.

Its apparent size can be misleading because Windows uses hard links. Some files shown in directory listings are shared with other system locations.

Do not manually delete files from WinSxS.

**Analyze component-store health**

Open Command Prompt as Administrator:

```cmd
DISM /Online /Cleanup-Image /AnalyzeComponentStore
```

The output reports component-store information and whether cleanup is recommended.

**Perform component-store cleanup**

```cmd
DISM /Online /Cleanup-Image /StartComponentCleanup
```

This removes superseded component versions that are eligible for cleanup.

**Reset the component-store cleanup baseline**

```cmd
DISM /Online /Cleanup-Image /StartComponentCleanup /ResetBase
```

ResetBase removes superseded component versions and prevents uninstalling existing installed updates.

Use it only when the loss of update-uninstall capability is acceptable.

# 🗁 Investigate Windows Installer Cache

Windows Installer maintains cached installation information and package files.

Some cached files are required for:

* Application repair.
* Software updates.
* Uninstallation.
* Windows Installer maintenance.

Do not manually delete files from:

```text
C:\Windows\Installer
```

Removing installer cache files can break application maintenance and uninstallation operations.

Use application uninstallers and supported cleanup tools instead.

# 🗁 Check Disk Usage with Command-Line Tools

Windows includes several utilities for inspecting storage.

**Check filesystem free space**

```cmd
fsutil volume diskfree C:
```

**List logical disks**

```cmd
wmic logicaldisk get caption,size,freespace
```

WMIC is deprecated and may not be available on newer Windows installations. Use PowerShell for modern automation.

**PowerShell alternative**

```powershell
Get-CimInstance Win32_LogicalDisk |
    Select-Object DeviceID,
        @{Name="SizeGB";Expression={[math]::Round($_.Size / 1GB, 2)}},
        @{Name="FreeGB";Expression={[math]::Round($_.FreeSpace / 1GB, 2)}}
```

# 🗁 Configure Storage Sense

Storage Sense automatically manages selected storage categories.

Open Storage Sense settings:

```cmd
start ms-settings:storagesense
```

**Configure Storage Sense**

1. Open Settings.
2. Navigate to System.
3. Select Storage.
4. Enable Storage Sense.
5. Configure the cleanup schedule.
6. Review temporary-file cleanup settings.
7. Configure Recycle Bin retention.
8. Configure Downloads cleanup only when appropriate.

Storage Sense can manage:

* Temporary files.
* Recycle Bin contents.
* Locally available cloud content, depending on configuration.
* Other supported cleanup categories.

Be cautious with automatic Downloads cleanup because it may remove files users intend to keep.

# 🗁 Move User Data to Another Volume

If the system drive is small, moving suitable user data to another volume can reduce pressure on `C:`.

Common candidates include:

* Documents.
* Downloads.
* Pictures.
* Videos.
* Desktop files.
* Project directories.
* Virtual machine storage.
* Large development assets.

**Move a known folder**

1. Open File Explorer.
2. Navigate to the user profile.
3. Right-click the folder.
4. Select Properties.
5. Open the Location tab when available.
6. Select Move.
7. Choose a destination folder on another volume.
8. Confirm the operation.

For development projects, configure IDEs, build tools, package managers, and virtual machines to use an appropriate storage location.

Do not move Windows system directories or application directories manually.

# 🗁 Move Application and Development Data

Software development environments can consume substantial disk space.

Common storage consumers include:

| Tool or Platform | Possible Storage Consumer |
|---|---|
| Docker Desktop | Container images, layers, volumes |
| WSL | Virtual Linux filesystem disks |
| Android Studio | SDKs, emulators, caches |
| Visual Studio | Workloads, SDKs, build artifacts |
| Node.js | Package caches and dependencies |
| npm | Package cache |
| pnpm | Package store |
| Composer | Package cache |
| Gradle | Dependency and build caches |
| Maven | Local dependency repository |
| Python | Virtual environments and package caches |
| Git | Repository history and object databases |

Inspect the relevant tool's storage configuration before removing data.

For example, npm cache information can be inspected with:

```cmd
npm cache verify
```

The npm cache can be cleaned when necessary:

```cmd
npm cache clean --force
```

This may require packages to be downloaded again.

For Docker, inspect disk consumption:

```cmd
docker system df
```

Remove unused Docker resources only after checking which images, containers, networks, and volumes are required.

# 🗁 Check for Large Log Files

Applications and services may generate large log files.

Common locations include:

```text
C:\ProgramData
C:\Windows\Logs
C:\Users\<username>\AppData\Local
C:\Users\<username>\AppData\Roaming
```

Inspect unusually large files and identify the application that generated them.

Do not blindly delete active logs or Windows diagnostic files. Some logs are required for troubleshooting, auditing, or application operation.

For application logs, use the application's supported retention or cleanup settings.

# 🗁 Troubleshoot Unexpected Disk-Space Consumption

Sometimes Windows reports very little free space even though visible files do not appear large enough to explain the usage.

Possible causes include:

* Hidden files.
* System-protected files.
* Restore points.
* Paging file.
* Hibernation file.
* Shadow copies.
* Windows component store.
* Application caches.
* Virtual machine disks.
* Files held open by applications.
* Filesystem metadata and allocation overhead.

**Inspect Volume Shadow Copy storage**

Open Command Prompt as Administrator:

```cmd
vssadmin list shadowstorage
```

List existing shadow copies:

```cmd
vssadmin list shadows
```

Shadow copies may consume substantial storage when System Protection or backup applications use them.

Do not delete shadow copies without understanding which recovery points or backup functions depend on them.

# 🗁 Check for Filesystem Errors

A filesystem problem can contribute to storage reporting inconsistencies or disk-access problems.

Inspect the filesystem:

```cmd
chkdsk C:
```

This performs a check and reports filesystem status.

For an online scan:

```cmd
chkdsk C: /scan
```

If repairs are required, schedule the appropriate repair operation.

```cmd
chkdsk C: /f
```

For the active system volume, Windows may request a restart to perform the repair.

Do not run repair operations casually on a disk suspected of physical failure. Protect important data first.

# 🗁 Identify Whether the Disk Is Actually Full

A volume may appear full because of filesystem allocation limits, quotas, or reserved storage rather than ordinary file consumption.

Check NTFS quota configuration when applicable.

Open the volume properties:

1. Open File Explorer.
2. Right-click the affected volume.
3. Select Properties.
4. Open the Quota tab if available.
5. Review quota settings.

On managed systems, user quotas may restrict available storage even when the volume itself has free capacity.

Also inspect whether the application is writing to a different volume than expected.

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["Low Disk Space or Disk Full Error"] --> B["Identify Affected Volume"]
    B --> C["Inspect Storage Usage"]
    C --> D{"Temporary Files or Recycle Bin Consume Space?"}
    D -->|Yes| E["Review and Remove Safe Cleanup Categories"]
    D -->|No| F["Find Large Files and Directories"]
    E --> G["Check Available Space"]
    F --> H{"Large User or Application Data?"}
    H -->|Yes| I["Move, Archive, or Remove Verified Unneeded Data"]
    H -->|No| J["Inspect System and Reserved Storage"]
    I --> G
    J --> K["Inspect Restore Points, Hibernation, Paging, and Component Store"]
    K --> L["Use Supported Windows Cleanup Methods"]
    L --> G
    G --> M{"Sufficient Free Space?"}
    M -->|No| N["Consider Storage Upgrade or Data Relocation"]
    M -->|Yes| O["Validate Applications and Windows Update"]
    N --> O
```

# 🗁 Practical Disk-Space Cleanup Checklist

Use this checklist when troubleshooting a Windows computer with insufficient free space.

* [ ] Identify the affected volume.
* [ ] Record total capacity and available free space.
* [ ] Inspect Windows Storage settings.
* [ ] Review temporary-file categories.
* [ ] Inspect the Recycle Bin.
* [ ] Review the Downloads folder.
* [ ] Identify unusually large files.
* [ ] Identify unusually large directories.
* [ ] Review installed applications.
* [ ] Inspect browser and application caches.
* [ ] Review Windows Update cleanup opportunities.
* [ ] Inspect restore-point and shadow-copy usage.
* [ ] Analyze the Windows component store.
* [ ] Review hibernation and paging-file requirements.
* [ ] Move suitable user data to another volume.
* [ ] Configure Storage Sense where appropriate.
* [ ] Verify free space after cleanup.
* [ ] Test Windows Update and essential applications.

# 🗁 Validate the Repair

After cleanup, verify that the affected volume has sufficient free space.

**PowerShell verification**

```powershell
Get-Volume |
    Where-Object DriveLetter |
    Select-Object DriveLetter,
        @{Name="TotalGB";Expression={[math]::Round($_.Size / 1GB, 2)}},
        @{Name="FreeGB";Expression={[math]::Round($_.SizeRemaining / 1GB, 2)}},
        @{Name="FreePercent";Expression={
            if ($_.Size -gt 0) {
                [math]::Round(($_.SizeRemaining / $_.Size) * 100, 2)
            }
        }}
```

**Confirm normal operation**

* Windows starts normally.
* Applications can save files.
* Windows Update can download and install updates.
* Temporary files can be created.
* User profiles remain accessible.
* No unexpected application data has been removed.
* Storage usage is stable after normal system activity.

There is no universal minimum free-space percentage for every Windows system. Required free capacity depends on disk size, workload, installed applications, update requirements, and future growth.

# 🗁 Preventive Measures

* Keep adequate free space on the Windows system volume.
* Enable Storage Sense with appropriate retention settings.
* Review Downloads and Desktop folders regularly.
* Remove unused applications through their uninstallers.
* Store large media and backup files on suitable secondary storage.
* Monitor virtual machines and development environments.
* Configure application cache retention where supported.
* Use cloud Files On-Demand when appropriate.
* Monitor Windows Update and temporary-file growth.
* Review restore-point storage allocation.
* Avoid storing large archives on the system drive unnecessarily.
* Maintain regular backups before deleting important data.
* Upgrade storage capacity when recurring cleanup is no longer sufficient.

# 🗁 Best Practices

* Identify the actual storage consumer before deleting files.
* Prefer Windows Settings and Disk Cleanup for routine cleanup.
* Review every cleanup category before confirming deletion.
* Never manually delete files from WinSxS or Windows Installer cache.
* Do not disable the paging file merely to reclaim space.
* Understand the consequences of disabling hibernation.
* Preserve rollback files until the rollback period is no longer needed.
* Treat synchronized cloud files carefully.
* Use PowerShell to automate safe storage reporting.
* Keep diagnostic logs when investigating recurring storage growth.
* Consider storage expansion for workloads with predictable growth.

# 🗁 Key Takeaways

* A full Windows volume can cause update failures, application errors, and performance problems.
* Storage settings and Disk Management help identify the affected volume and storage state.
* Temporary files, caches, user data, and installed applications are common storage consumers.
* Disk Cleanup and Storage Sense provide supported cleanup mechanisms.
* PowerShell can identify large files and report available capacity.
* The Windows component store and installer cache must not be cleaned manually.
* Hibernation, paging files, restore points, and shadow copies can consume substantial storage.
* Development tools, containers, virtual machines, and package caches can increase storage usage quickly.
* Regular monitoring and appropriate data placement help prevent recurring disk-space problems.
