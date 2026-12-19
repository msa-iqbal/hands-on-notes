# macOS Disk Space Full Troubleshooting

A disk-space-full problem occurs when the available storage on a Mac becomes insufficient for macOS, applications, or users to perform normal operations.

Common symptoms include:

* macOS displays a startup disk almost full notification.
* Applications cannot save files.
* Software installations fail.
* macOS updates cannot be downloaded or installed.
* Temporary files cannot be created.
* Applications crash or become unresponsive.
* System performance becomes noticeably slower.
* The Mac cannot complete startup or login operations.
* iCloud Drive or other synchronization services stop working correctly.

Disk-space problems can affect both internal and external storage devices. However, the startup disk requires particular attention because macOS needs free working space for temporary files, updates, virtual memory, caches, and system operations.

The objective is to identify what is consuming storage, safely recover space, and prevent the problem from recurring.

# 🗁 Understand macOS Storage

### 🖆 Storage Categories

macOS classifies storage usage into several categories.

| Category | Description |
|---|---|
| Applications | Installed applications and their supporting files |
| Documents | Personal files, downloads, archives, and other documents |
| Photos | Photos and videos stored in the Photos library |
| Music | Music files and related media |
| Mail | Email messages and attachments |
| Messages | Conversations and attachments |
| macOS | Operating system files and system components |
| System Data | Caches, logs, application support files, virtual memory, and other system-managed data |
| Other Users | Files belonging to other user accounts |

The displayed categories are estimates and may take time to recalculate.

### 🖆 Available Space Versus Purgeable Space

macOS may report storage as available even when some of it is classified as purgeable.

Purgeable space includes data macOS considers eligible for removal when additional storage is needed, such as certain caches or locally stored copies of cloud-synchronized files.

Do not assume that all purgeable space can be immediately reclaimed manually.

### 🖆 APFS Storage Sharing

APFS containers can contain multiple volumes that share available storage.

For example, the startup disk may contain separate System and Data volumes.

```mermaid
flowchart TD
    A["Physical SSD"] --> B["APFS Container"]
    B --> C["System Volume"]
    B --> D["Data Volume"]
    B --> E["Recovery Volume"]
    B --> F["Other APFS Volumes"]

    D --> G["User Files"]
    D --> H["Applications"]
    D --> I["Application Support"]
    D --> J["Caches and Temporary Data"]
```

The amount of space reported by individual volumes may not represent independent physical storage capacity.

# 🗁 Initial Diagnosis

### 🖆 Check Storage in System Settings

1. Open **System Settings**.
2. Select **General**.
3. Open **Storage**.
4. Wait for macOS to calculate storage usage.
5. Review the category breakdown.
6. Identify the largest storage consumers.

The exact interface and available recommendations depend on the macOS version.

### 🖆 Check Storage Through About This Mac

On some macOS versions:

1. Open the Apple menu.
2. Select **About This Mac**.
3. Open **Storage**.
4. Review the available storage information.

Newer versions primarily expose storage management through System Settings.

### 🖆 Check Available Disk Space in Terminal

Display filesystem usage:

```bash
df -h
```

Example:

```text
Filesystem      Size    Used   Avail Capacity
/dev/disk3s1    460Gi   420Gi   20Gi    96%
```

The actual device identifiers and values vary.

Focus on the filesystem containing the startup Data volume and other affected mounted filesystems.

### 🖆 Check Disk and Volume Information

```bash
diskutil list
```

Inspect the startup disk:

```bash
diskutil info /
```

Display APFS container information:

```bash
diskutil apfs list
```

These commands help identify the physical disk, APFS container, volumes, and available capacity.

# 🗁 Identify Large Files and Directories

### 🖆 Find Large Files

Use `find` to locate files larger than a specified size.

Example: Find files larger than 1 GB in the user's home directory:

```bash
find "$HOME" -type f -size +1G -print 2>/dev/null
```

Find files larger than 500 MB:

```bash
find "$HOME" -type f -size +500M -print 2>/dev/null
```

These commands inspect the user's home directory and may take time on large storage devices.

### 🖆 Find Large Directories

Use `du` to inspect directory sizes:

```bash
du -sh ~/Downloads
du -sh ~/Documents
du -sh ~/Desktop
du -sh ~/Movies
du -sh ~/Pictures
```

Display the largest immediate subdirectories in the home directory:

```bash
du -sh "$HOME"/* 2>/dev/null | sort -h
```

For a more detailed view:

```bash
du -h -d 2 "$HOME" 2>/dev/null | sort -h
```

The `-d` option specifies the directory traversal depth.

### 🖆 Inspect Hidden Directories

Hidden application data can consume substantial storage.

Common locations include:

* `~/Library/Application Support`
* `~/Library/Caches`
* `~/Library/Containers`
* `~/Library/Group Containers`
* `~/Library/Logs`
* `~/Library/Developer`

Inspect their sizes:

```bash
du -sh ~/Library/Application\ Support
du -sh ~/Library/Caches
du -sh ~/Library/Containers
du -sh ~/Library/Group\ Containers
du -sh ~/Library/Logs
du -sh ~/Library/Developer
```

Do not delete these directories wholesale. They may contain application databases, user settings, downloaded content, and other important data.

# 🗁 Clean Downloads and Personal Files

### 🖆 Review the Downloads Folder

The Downloads directory frequently contains:

* DMG installers.
* PKG installers.
* ZIP archives.
* Extracted application packages.
* Large videos.
* Duplicate documents.
* Old backup files.

Inspect its size:

```bash
du -sh ~/Downloads
```

Open Finder and review the folder.

Remove only files that are no longer required.

### 🖆 Remove Unnecessary Installers

After successfully installing an application, its original installer may no longer be needed.

Common examples include:

* `.dmg`
* `.pkg`
* `.zip`

Confirm that the application is installed and functioning before deleting its installer.

### 🖆 Review Desktop and Documents

Large files saved on the Desktop or in Documents may be overlooked.

Inspect:

```bash
du -sh ~/Desktop
du -sh ~/Documents
```

Move important files to an appropriate storage location or backup destination.

### 🖆 Review Large Media Files

Videos, recordings, and high-resolution images can consume substantial storage.

Inspect:

```bash
du -sh ~/Movies
du -sh ~/Pictures
```

Review large files in Finder using list view and size sorting.

If using an external drive, confirm that the files have been copied successfully before removing the originals.

# 🗁 Empty Trash

Deleting files in Finder does not immediately reclaim storage if they remain in Trash.

### 🖆 Empty Trash Through Finder

1. Open Finder.
2. Open Trash.
3. Review its contents.
4. Confirm that no required files remain.
5. Select **Empty Trash**.

### 🖆 Check Trash Size

```bash
du -sh ~/.Trash 2>/dev/null
```

The command may not account for every trash location on all mounted volumes.

External drives can have their own Trash directories.

Emptying Trash permanently removes the selected files from normal user recovery workflows. Confirm the contents before proceeding.

# 🗁 Manage Application Storage

### 🖆 Identify Large Applications

Open:

**System Settings → General → Storage → Applications**

Review applications by size where the interface provides this information.

Remove applications that are no longer required.

### 🖆 Uninstall Applications Properly

For applications that provide an uninstaller:

1. Locate the application's uninstaller.
2. Run it.
3. Follow the vendor's instructions.
4. Restart the application environment if required.

For applications installed through the App Store:

1. Open Finder.
2. Navigate to Applications.
3. Remove the application using the supported macOS procedure.

Some applications store supporting files in:

* `~/Library/Application Support`
* `~/Library/Preferences`
* `~/Library/Caches`
* `~/Library/Containers`

Remove supporting files only when their ownership and purpose are understood.

### 🖆 Inspect Application Support Storage

```bash
du -sh ~/Library/Application\ Support/* 2>/dev/null | sort -h
```

This can identify large application data directories.

Before removing anything, check whether it contains:

* Project files.
* Databases.
* User profiles.
* Downloaded content.
* Application libraries.
* Synchronization data.

# 🗁 Clear Application Caches Safely

Caches are temporary or regenerable data used to improve application performance.

However, not every directory named Cache is disposable.

### 🖆 Inspect User Cache Size

```bash
du -sh ~/Library/Caches
```

Inspect individual cache directories:

```bash
du -sh ~/Library/Caches/* 2>/dev/null | sort -h
```

### 🖆 Clear a Specific Application Cache

A safer approach is:

1. Quit the affected application.
2. Identify its cache directory.
3. Confirm that the directory contains regenerable cache data.
4. Remove only the intended cache files.
5. Reopen the application.

Some applications may rebuild their caches and temporarily run more slowly afterward.

### 🖆 Avoid Blind Cache Deletion

Do not routinely execute broad deletion commands such as:

```bash
rm -rf ~/Library/Caches/*
```

A broad deletion can remove data an application expects to retain and may create unexpected behavior.

Prefer application-specific cleanup procedures.

# 🗁 Manage Xcode and Developer Storage

Development tools can consume substantial storage through SDKs, simulators, build artifacts, package caches, and device support files.

### 🖆 Inspect Xcode Storage

```bash
du -sh ~/Library/Developer/Xcode
```

Inspect DerivedData:

```bash
du -sh ~/Library/Developer/Xcode/DerivedData
```

### 🖆 Remove Xcode DerivedData

DerivedData contains generated build artifacts and indexes.

Close Xcode before cleanup.

Remove DerivedData:

```bash
rm -rf ~/Library/Developer/Xcode/DerivedData/*
```

Xcode can regenerate required build artifacts when projects are built again.

### 🖆 Inspect iOS Device Backups

Device backups may consume significant storage.

Open:

**System Settings → General → Storage**

Review available iOS backup management options where supported.

You can also inspect the traditional backup location:

```bash
du -sh ~/Library/Application\ Support/MobileSync/Backup 2>/dev/null
```

Remove backups only after confirming that another required backup exists or that the old backup is no longer needed.

### 🖆 Inspect Simulator Storage

List available simulators:

```bash
xcrun simctl list devices
```

Inspect simulator storage:

```bash
du -sh ~/Library/Developer/CoreSimulator 2>/dev/null
```

Remove unused simulator devices through Xcode's supported device management interface.

Do not manually delete simulator data that contains important testing information.

### 🖆 Clean Build Artifacts

For a project using Xcode, generated build products may be removed through:

**Product → Clean Build Folder**

The shortcut is:

```text
Shift + Command + K
```

This removes generated build artifacts for the selected project and configuration.

# 🗁 Manage Package Manager Caches

Package managers can accumulate downloaded packages, metadata, and build artifacts.

### 🖆 Homebrew

Inspect Homebrew cache size:

```bash
du -sh "$(brew --cache)"
```

Review cleanup information:

```bash
brew cleanup -n
```

Remove obsolete cached downloads and old package versions:

```bash
brew cleanup
```

Review the output before running cleanup if package versions are needed for development or rollback.

### 🖆 npm

Inspect npm cache:

```bash
npm cache verify
```

Inspect its cache directory:

```bash
npm config get cache
```

Remove cached content when necessary:

```bash
npm cache clean --force
```

The npm cache is generally regenerable, but cleanup can require packages to be downloaded again.

### 🖆 Yarn

Inspect the Yarn cache:

```bash
yarn cache dir
```

For Yarn versions that support the command:

```bash
yarn cache clean
```

Command behavior varies between Yarn Classic and modern Yarn releases.

### 🖆 pnpm

Inspect the pnpm store:

```bash
pnpm store path
```

Prune unreferenced packages:

```bash
pnpm store prune
```

Pruning removes packages that are no longer referenced by projects known to the store.

### 🖆 Composer

Inspect the Composer cache:

```bash
composer config --global cache-dir
```

Clear Composer cache:

```bash
composer clear-cache
```

Dependencies may need to be downloaded again during future installations.

### 🖆 Python

Inspect Python package cache:

```bash
python3 -m pip cache dir
```

Inspect cached package files:

```bash
python3 -m pip cache info
```

Remove cached package data:

```bash
python3 -m pip cache purge
```

This does not uninstall packages from active Python environments.

# 🗁 Manage Docker Storage

Docker images, containers, build cache, and volumes can consume substantial disk space.

### 🖆 Inspect Docker Storage

```bash
docker system df
```

Display detailed storage usage:

```bash
docker system df -v
```

### 🖆 Remove Unused Containers

```bash
docker container prune
```

This removes stopped containers after confirmation.

### 🖆 Remove Unused Images

```bash
docker image prune
```

Remove all images not used by existing containers:

```bash
docker image prune -a
```

The second command may remove images needed for future work and force them to be downloaded again.

### 🖆 Remove Build Cache

```bash
docker builder prune
```

For a more extensive cleanup:

```bash
docker builder prune -a
```

This can increase build times when previously cached layers are needed again.

### 🖆 Remove Unused Networks

```bash
docker network prune
```

### 🖆 Remove Unused Volumes

```bash
docker volume prune
```

Volumes may contain databases, uploads, and application data.

Never remove Docker volumes without confirming that their data is backed up or no longer required.

### 🖆 General Docker Cleanup

```bash
docker system prune
```

This removes selected unused Docker resources.

A more aggressive command is:

```bash
docker system prune -a
```

This can remove unused images as well as other unused resources.

Do not add `--volumes` casually. Volume cleanup can permanently remove application data.

# 🗁 Manage iCloud Storage

iCloud Drive can maintain local copies of cloud files on the Mac.

### 🖆 Review iCloud Drive Storage

1. Open **System Settings**.
2. Select the Apple Account section.
3. Open iCloud.
4. Review iCloud Drive synchronization settings.
5. Check available storage management options.

The interface may differ by macOS version.

### 🖆 Optimize Mac Storage

When Optimize Mac Storage is enabled, macOS can remove eligible local copies of files while retaining them in iCloud.

This may reclaim local storage when space is needed.

Cloud-only files may require an internet connection before they can be downloaded again.

### 🖆 Remove Local Downloads Carefully

For files synchronized through iCloud Drive, use Finder's supported storage management options, such as removing a local download when available.

Do not assume that deleting a synchronized file locally will only remove its local copy. Normal deletion may propagate to iCloud and other synchronized devices.

# 🗁 Manage Photos and Media Libraries

Photos libraries can occupy large amounts of storage.

### 🖆 Check Photos Library Size

The default Photos library is commonly located at:

```text
~/Pictures/Photos Library.photoslibrary
```

Inspect its size:

```bash
du -sh ~/Pictures/Photos\ Library.photoslibrary
```

### 🖆 Optimize Mac Storage for Photos

If using iCloud Photos:

1. Open Photos.
2. Open Photos Settings.
3. Select iCloud.
4. Review the iCloud Photos configuration.
5. Enable Optimize Mac Storage if appropriate.

macOS may retain smaller local versions while storing full-resolution originals in iCloud.

### 🖆 Export and Archive Large Videos

For large media collections:

1. Identify large video files.
2. Export or copy the required originals.
3. Store them on a separate backup destination.
4. Verify that the copied files are readable.
5. Remove the local copies only after verification.

Do not manually delete individual files from inside the Photos library package. Use Photos to manage its library.

# 🗁 Manage Mail and Message Attachments

Email attachments and message media can consume substantial storage.

### 🖆 Inspect Mail Storage

```bash
du -sh ~/Library/Mail 2>/dev/null
```

Use the Mail application to remove unnecessary messages and attachments.

### 🖆 Inspect Messages Storage

```bash
du -sh ~/Library/Messages 2>/dev/null
```

Review large attachments through Messages and remove only content that is no longer required.

Do not manually delete message databases or application-managed storage files.

# 🗁 Manage Time Machine Local Snapshots

Time Machine may maintain local snapshots on APFS volumes.

These snapshots can consume storage but are generally managed automatically by macOS.

### 🖆 List Local Snapshots

```bash
tmutil listlocalsnapshots /
```

### 🖆 Check Time Machine Status

```bash
tmutil status
```

### 🖆 Thin Local Snapshots

macOS provides a snapshot thinning operation:

```bash
sudo tmutil thinlocalsnapshots / 10000000000 4
```

The example requests approximately 10 GB of thinning, subject to what macOS can reclaim.

Snapshot thinning is managed by Time Machine and may not free the exact requested amount.

Do not manually delete APFS snapshots using unsupported procedures.

# 🗁 Manage System Data

System Data can include:

* Application support data.
* Caches.
* Logs.
* Temporary files.
* Virtual memory files.
* Local snapshots.
* Device backups.
* Developer tools.
* Other files that do not fit the displayed categories.

### 🖆 Inspect System Data Contributors

Start with:

```bash
du -sh ~/Library/* 2>/dev/null | sort -h
```

Inspect common locations:

```bash
du -sh ~/Library/Application\ Support
du -sh ~/Library/Developer
du -sh ~/Library/Containers
du -sh ~/Library/Group\ Containers
du -sh ~/Library/Logs
```

Some system-managed directories are protected and may not be fully visible to ordinary users.

### 🖆 Inspect Logs

User logs:

```bash
du -sh ~/Library/Logs
```

System logs:

```bash
du -sh /var/log
```

Do not manually remove active system logs. Use supported log management procedures and investigate applications producing unusually large logs.

### 🖆 Inspect Temporary Files

Temporary files may be stored in system-managed temporary directories.

Inspect temporary directory usage:

```bash
du -sh /private/tmp 2>/dev/null
```

Do not indiscriminately delete files from `/private/tmp` or other system-managed temporary directories while macOS is running.

Applications and services may still be using those files.

# 🗁 Troubleshoot macOS Updates Failing Because of Low Storage

macOS updates require free storage for downloaded installers, temporary files, installation preparation, and system operations.

### 🖆 Check Available Space

```bash
df -h /
```

Also inspect the startup Data volume and APFS container:

```bash
diskutil apfs list
```

### 🖆 Free Storage Before Updating

Prioritize:

* Large personal files that have been backed up.
* Unnecessary installers.
* Old application downloads.
* Unneeded developer build artifacts.
* Obsolete package caches.
* Unneeded Docker resources.

Avoid deleting system files to make room for updates.

### 🖆 Retry the Update

1. Restart the Mac.
2. Confirm sufficient available storage.
3. Connect to a reliable network.
4. Open **System Settings → General → Software Update**.
5. Retry the update.

The required free space varies by macOS release, update size, hardware, and installation method. Follow the installer’s reported storage requirement rather than relying on a fixed universal number.

# 🗁 Troubleshoot Startup Disk Almost Full Warnings

A startup disk warning may appear even when the Mac is still operating.

### 🖆 Identify the Startup Volume

```bash
diskutil info /
```

Check available storage:

```bash
df -h /
```

### 🖆 Review Large User Files

```bash
du -sh ~/Downloads
du -sh ~/Movies
du -sh ~/Pictures
du -sh ~/Documents
```

### 🖆 Restart After Cleanup

After removing unnecessary files:

1. Empty Trash.
2. Close applications.
3. Restart the Mac.
4. Recheck available storage.

A restart may release temporary files and resources that were in use.

# 🗁 Recover Space When macOS Cannot Start Normally

When the startup disk is full, macOS may fail to complete startup or login.

### 🖆 Start macOS Recovery

For Apple silicon:

1. Shut down the Mac.
2. Press and hold the power button.
3. Wait for startup options to appear.
4. Select Options.
5. Continue into macOS Recovery.

For Intel Macs:

1. Shut down the Mac.
2. Turn on the Mac.
3. Immediately hold Command-R.
4. Release the keys when Recovery starts.

### 🖆 Inspect the Startup Disk

1. Open Disk Utility.
2. Select **View → Show All Devices**.
3. Inspect the internal disk and APFS volumes.
4. Confirm that the Data volume is present and accessible.

### 🖆 Back Up Important Data

If the Data volume is accessible, prioritize copying important files to a suitable external destination.

Use Finder or supported Recovery tools when available.

Do not erase, repartition, or reinstall macOS before considering data recovery.

### 🖆 Remove Only Identified Unnecessary Files

If using Terminal in Recovery, first identify the mounted Data volume and inspect its contents.

Do not assume that the startup volume has the same mount path in Recovery as it does during normal startup.

Use the actual mount path reported by Disk Utility or Terminal.

Avoid deleting unknown system files, application databases, or user library directories.

# 🗁 Check Storage After Cleanup

### 🖆 Recheck Filesystem Usage

```bash
df -h
```

### 🖆 Recheck APFS Storage

```bash
diskutil apfs list
```

### 🖆 Recheck Large Directories

```bash
du -sh ~/Downloads
du -sh ~/Library/Caches
du -sh ~/Library/Developer
```

### 🖆 Verify Application Functionality

After cleanup:

* Open frequently used applications.
* Confirm that documents can be saved.
* Test software installation if that was the original problem.
* Confirm that synchronization services are operating.
* Check whether macOS updates can proceed.
* Review storage usage again after a restart.

# 🗁 Common Mistakes to Avoid

* Deleting files without checking their purpose.
* Emptying Trash before reviewing its contents.
* Removing application support directories indiscriminately.
* Deleting Photos library contents manually.
* Removing Message or Mail databases.
* Deleting Docker volumes without checking their data.
* Removing Time Machine snapshots through unsupported methods.
* Deleting active system temporary files.
* Assuming all System Data is unnecessary.
* Treating purgeable storage as immediately reclaimable.
* Using `rm -rf` against broad system directories.
* Removing local iCloud files without understanding synchronization behavior.
* Deleting backups before confirming another usable backup exists.
* Reinstalling macOS as the first response to a storage problem.

# 🗁 Troubleshooting Decision Workflow

```mermaid
flowchart TD
    A["Startup disk almost full"] --> B["Check Storage in System Settings"]
    B --> C["Check df -h and APFS usage"]
    C --> D["Identify largest storage categories"]

    D --> E{"Largest storage consumer?"}

    E -->|Personal files| F["Review Downloads, Documents, and media"]
    E -->|Applications| G["Uninstall unnecessary applications"]
    E -->|Developer data| H["Clean identified build artifacts and caches"]
    E -->|Docker| I["Inspect Docker images, containers, and volumes"]
    E -->|Cloud data| J["Review iCloud and local downloads"]
    E -->|System Data| K["Inspect snapshots, logs, and application support"]

    F --> L["Back up required data and remove unnecessary files"]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M["Empty Trash and restart"]
    M --> N["Recheck available storage"]
    N --> O{"Sufficient free space?"}

    O -->|Yes| P["Verify normal system operation"]
    O -->|No| Q["Investigate remaining storage consumers"]
    Q --> D
```

# 🗁 Preventive Maintenance

* Keep adequate free space on the startup disk.
* Review storage usage periodically.
* Remove obsolete installers and downloads.
* Archive large media files.
* Uninstall applications that are no longer required.
* Clean development caches using package-manager commands.
* Monitor Docker images, build cache, and volumes.
* Review old device backups.
* Manage iCloud local storage appropriately.
* Keep Time Machine backups configured.
* Avoid storing the only copy of important files on the startup disk.
* Monitor applications that generate unusually large logs or caches.
* Maintain regular backups before major cleanup operations.

# 🗁 Quick Reference Commands

| Purpose | Command |
|---|---|
| Check filesystem usage | `df -h` |
| List disks | `diskutil list` |
| Inspect startup disk | `diskutil info /` |
| Inspect APFS storage | `diskutil apfs list` |
| Find files larger than 1 GB | `find "$HOME" -type f -size +1G -print 2>/dev/null` |
| Inspect home directory sizes | `du -sh "$HOME"/* 2>/dev/null` |
| Inspect Downloads | `du -sh ~/Downloads` |
| Inspect user caches | `du -sh ~/Library/Caches` |
| Inspect Xcode data | `du -sh ~/Library/Developer/Xcode` |
| Inspect Docker storage | `docker system df` |
| Clean Homebrew cache | `brew cleanup` |
| Verify npm cache | `npm cache verify` |
| Prune pnpm store | `pnpm store prune` |
| Inspect Time Machine snapshots | `tmutil listlocalsnapshots /` |
| Check Time Machine status | `tmutil status` |

# 🗁 Final Checklist

* [ ] Checked storage usage in System Settings.
* [ ] Identified the startup disk and APFS container.
* [ ] Checked available filesystem space.
* [ ] Identified the largest files and directories.
* [ ] Reviewed Downloads, Documents, Desktop, and media files.
* [ ] Reviewed application storage.
* [ ] Inspected developer and package-manager caches where applicable.
* [ ] Checked Docker storage where applicable.
* [ ] Reviewed iCloud and local synchronization storage.
* [ ] Checked Time Machine local snapshots.
* [ ] Backed up important files before removal.
* [ ] Removed only identified unnecessary data.
* [ ] Emptied Trash after reviewing its contents.
* [ ] Restarted the Mac.
* [ ] Rechecked available storage.
* [ ] Verified that applications and macOS operate normally.
* [ ] Documented the cause and corrective action.

Effective disk-space troubleshooting starts with identifying the actual storage consumer. Remove only data that is safe to regenerate or that has been backed up, and preserve system-managed files and application data unless their purpose is clearly understood.
