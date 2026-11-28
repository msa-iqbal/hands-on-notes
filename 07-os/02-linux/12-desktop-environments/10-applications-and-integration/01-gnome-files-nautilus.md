# GNOME Files (Nautilus) in Ubuntu

GNOME Files, commonly known as Nautilus, is the default graphical file manager in the GNOME desktop environment. It provides an interface for browsing directories, managing files, accessing storage devices, connecting to network locations, and organizing personal data.

Ubuntu uses GNOME Files as its default file manager. It integrates with the GNOME desktop, GTK, desktop search, file associations, removable storage, and other system services.

This document explains Nautilus, its interface, file-management operations, useful keyboard shortcuts, configuration options, command-line integration, and troubleshooting techniques.

# 🗁 Understanding GNOME Files

GNOME Files is a graphical file manager designed to make filesystem operations accessible without requiring terminal commands.

Its main responsibilities include:

* Browsing directories and files.
* Creating, copying, moving, renaming, and deleting files.
* Managing folders.
* Accessing removable storage.
* Browsing network locations.
* Displaying file properties and permissions.
* Searching for files.
* Managing bookmarks and frequently used locations.
* Opening files with associated applications.
* Mounting and unmounting supported storage devices.

Nautilus provides a graphical interface to the filesystem. It does not replace the underlying Linux filesystem permissions, ownership rules, or storage-management mechanisms.

# 🗁 Opening GNOME Files

There are several ways to open GNOME Files.

**From the application overview**

1. Press the Super key.
2. Search for `Files`.
3. Select the Files application.

**From the Ubuntu Dock**

Click the Files icon if it is pinned to the dock.

**Using the terminal**

```bash
nautilus
```

Open the home directory:

```bash
nautilus ~
```

Open a specific directory:

```bash
nautilus ~/Documents
```

Open the current directory:

```bash
nautilus .
```

Open a directory in a new window:

```bash
nautilus --new-window ~/Downloads
```

The exact command-line options depend on the installed Nautilus version. Check available options with:

```bash
nautilus --help
```

# 🗁 GNOME Files Interface

The Nautilus interface contains several important components.

**Header Bar**

The header bar provides navigation controls, location information, search, view options, and application menus.

**Sidebar**

The sidebar provides quick access to common locations, such as:

* Home.
* Recent.
* Starred.
* Desktop.
* Documents.
* Downloads.
* Music.
* Pictures.
* Videos.
* Other mounted locations.
* Bookmarks.

The available entries depend on the system configuration.

**Main File View**

The main area displays files and directories in the selected location.

It supports different viewing modes, including:

* Grid view.
* List view.

**Location Navigation**

The location controls allow users to move between directories and navigate to specific paths.

**Search**

The search interface helps locate files and folders by name and, depending on available indexing and search providers, other supported attributes.

# 🗁 Understanding the Linux Directory Structure

Nautilus provides access to the standard Linux filesystem hierarchy.

Important directories include:

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | User home directories |
| `/root` | Root user's home directory |
| `/etc` | System configuration files |
| `/usr` | Installed applications and shared resources |
| `/var` | Variable application and system data |
| `/tmp` | Temporary files |
| `/opt` | Optional third-party software |
| `/mnt` | Common manual mount point |
| `/media` | Common removable-media mount location |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/sys` | Kernel and device information |

The root directory `/` is different from the root user's home directory `/root`.

A normal user can browse many system directories but cannot modify protected files without appropriate permissions.

# 🗁 Navigating Directories

Nautilus supports several navigation methods.

**Open a directory**

Double-click a folder to enter it.

**Navigate to the parent directory**

Use the navigation controls or press:

```text
Alt + Up
```

**Navigate backward**

```text
Alt + Left
```

**Navigate forward**

```text
Alt + Right
```

**Open the home directory**

```text
Alt + Home
```

**Enter a location manually**

Press:

```text
Ctrl + L
```

Enter a filesystem path, such as:

```text
/home/user/Documents
```

You can also enter a supported URI, such as:

```text
sftp://user@example.com
```

The URI requires a reachable server and appropriate authentication.

# 🗁 Creating Files and Directories

Nautilus supports creating folders and certain types of files.

**Create a folder**

1. Open the target directory.
2. Right-click an empty area.
3. Select New Folder.
4. Enter a folder name.
5. Confirm the operation.

The common keyboard shortcut is:

```text
Ctrl + Shift + N
```

**Create a file**

The available New Document options depend on installed templates.

If no templates are available, create files from the terminal.

Create a text file:

```bash
touch ~/Documents/notes.txt
```

Create a directory:

```bash
mkdir ~/Documents/projects
```

Create nested directories:

```bash
mkdir -p ~/Documents/projects/web/frontend
```

The `-p` option creates missing parent directories and does not report an error when the target directory already exists.

# 🗁 Copying Files and Directories

Nautilus provides graphical copy and paste operations.

Select one or more files, then press:

```text
Ctrl + C
```

Navigate to the destination and press:

```text
Ctrl + V
```

You can also use the context menu.

Copy a directory from the terminal:

```bash
cp -r ~/Documents/project ~/Backups/
```

Copy a file while preserving its timestamps and permissions where supported:

```bash
cp -a ~/Documents/notes.txt ~/Backups/
```

For large directory trees, `rsync` provides more control:

```bash
rsync -avh ~/Documents/project/ ~/Backups/project/
```

The trailing slash on the source directory means that its contents are copied into the destination directory.

# 🗁 Moving Files and Directories

To move files using Nautilus:

1. Select the required files.
2. Press `Ctrl + X`.
3. Navigate to the destination.
4. Press `Ctrl + V`.

Move a file using the terminal:

```bash
mv ~/Downloads/report.pdf ~/Documents/
```

Move a directory:

```bash
mv ~/Documents/project ~/Projects/
```

Moving files between filesystems may involve copying the data and removing the original after a successful transfer.

# 🗁 Renaming Files and Directories

Select a file and press:

```text
F2
```

Enter the new name and confirm.

Rename a file from the terminal:

```bash
mv old-name.txt new-name.txt
```

Rename a directory:

```bash
mv old-directory new-directory
```

Be careful when renaming files used by scripts, applications, or configuration references.

# 🗁 Deleting and Restoring Files

Nautilus normally moves deleted files to the Trash when the operation is supported.

Delete a selected file:

```text
Delete
```

Restore a file:

1. Open Trash.
2. Find the deleted file.
3. Right-click it.
4. Select Restore.

Permanently delete a selected file:

```text
Shift + Delete
```

Permanently deleting files bypasses the normal Trash workflow.

From the terminal, remove a file:

```bash
rm ~/Documents/notes.txt
```

Remove an empty directory:

```bash
rmdir ~/Documents/old-project
```

Remove a directory and its contents:

```bash
rm -r ~/Documents/old-project
```

Terminal deletion commands can be destructive. Verify the target path before executing them.

# 🗁 Selecting Multiple Files

Nautilus supports several selection methods.

**Select one file**

Click the file.

**Select multiple individual files**

Hold `Ctrl` while clicking files.

**Select a range**

Select the first file, hold `Shift`, and select the last file.

**Select everything**

```text
Ctrl + A
```

**Clear selection**

Click an empty area of the file view.

These methods are useful when copying, moving, deleting, or organizing multiple files.

# 🗁 Grid View and List View

Nautilus provides different ways to display directory contents.

**Grid View**

Displays files as icons or thumbnails.

Useful for:

* Images.
* Videos.
* Documents.
* General visual browsing.

**List View**

Displays files in rows with additional information.

Depending on the version and configuration, columns can include:

* Name.
* Size.
* Type.
* Modified date.

Use the view controls in the header bar to switch between supported layouts.

List view is particularly useful when working with large directories.

# 🗁 Sorting and Organizing Files

Nautilus can organize files according to different properties.

Common sorting options include:

* Name.
* Size.
* File type.
* Modification time.

You can also change the sort direction and display preferences through the view controls.

For more advanced file organization, use command-line tools such as:

```bash
ls -lah
```

Sort files by modification time:

```bash
ls -lt
```

Display files in human-readable size order:

```bash
ls -lhS
```

These commands provide additional control when inspecting large directories.

# 🗁 Hidden Files and Directories

Linux uses a leading dot to identify hidden files and directories in conventional file browsing.

Examples include:

```text
.bashrc
.profile
.config/
.local/
.ssh/
```

Show or hide hidden files in Nautilus:

```text
Ctrl + H
```

List hidden files from the terminal:

```bash
ls -la
```

Display the user's configuration directory:

```bash
nautilus ~/.config
```

Hidden does not mean protected or encrypted. It only affects normal directory listing behavior.

# 🗁 Searching for Files

Nautilus provides a graphical search interface.

To search:

1. Open the target directory.
2. Press `Ctrl + F`.
3. Enter a search term.
4. Review the matching results.

Search behavior depends on the GNOME Files version, configured search locations, and available search services.

For a terminal-based search, use `find`.

Search for a file by name:

```bash
find ~/Documents -name "report.pdf"
```

Search without case sensitivity:

```bash
find ~/Documents -iname "*.pdf"
```

Search for directories:

```bash
find ~/Projects -type d -name "frontend"
```

Search for files modified within the last seven days:

```bash
find ~/Documents -type f -mtime -7
```

For indexed full-text searches, additional tools such as `tracker3` may be available depending on the Ubuntu release.

# 🗁 File Properties

Nautilus provides a Properties dialog for inspecting files and directories.

Right-click a file and select Properties.

Depending on the file and filesystem, the dialog can display:

* File name.
* File type.
* File size.
* Storage location.
* Modification time.
* Access permissions.
* Ownership information.
* Available metadata.

Properties are useful for investigating file access and storage issues.

# 🗁 Linux File Permissions

Linux files use permission bits to control access.

The three primary permission categories are:

* User: file owner.
* Group: associated group.
* Others: everyone else.

The common permissions are:

| Permission | Meaning | Numeric value |
|---|---|---|
| Read (`r`) | Read file contents or list a directory | 4 |
| Write (`w`) | Modify a file or directory entries | 2 |
| Execute (`x`) | Execute a file or traverse a directory | 1 |

Example permission:

```text
-rwxr-xr--
```

This represents:

* Owner: read, write, execute.
* Group: read, execute.
* Others: read.

Inspect permissions:

```bash
ls -l ~/Documents/notes.txt
```

Change permissions:

```bash
chmod 644 ~/Documents/notes.txt
```

Make a script executable:

```bash
chmod +x script.sh
```

Change file ownership:

```bash
sudo chown username:username ~/Documents/notes.txt
```

Replace `username` with the actual account name.

Nautilus may expose permission controls through the Properties dialog, but the available controls depend on file ownership, filesystem support, and administrative privileges.

# 🗁 Understanding File and Directory Permissions

Directory permissions behave differently from regular file permissions.

For directories:

* Read allows listing directory entries.
* Write allows creating, deleting, and renaming entries when other required permissions are satisfied.
* Execute allows traversing the directory and accessing entries when permissions permit.

For a user to access a file through a directory path, execute permission is generally required on each parent directory.

This distinction is important when troubleshooting permission problems in shared project folders.

# 🗁 Accessing Removable Storage

Nautilus integrates with supported removable storage devices.

Examples include:

* USB flash drives.
* External hard disks.
* Memory cards.
* External SSDs.

When a supported device is connected, it may appear in the Nautilus sidebar.

Typical operations include:

* Opening the device.
* Browsing its files.
* Copying data.
* Ejecting or unmounting the device.

Before removing storage devices, use the eject or unmount option when available.

This helps ensure pending writes are completed.

# 🗁 Mounting and Unmounting Storage

Linux makes filesystems accessible through mount points.

Display mounted filesystems:

```bash
findmnt
```

Display filesystem usage:

```bash
df -h
```

List block devices:

```bash
lsblk -f
```

A removable device may be mounted automatically by the desktop.

You can manually mount a filesystem when required, but the correct device and mount point must be identified first.

Example:

```bash
sudo mkdir -p /mnt/external
sudo mount /dev/sdb1 /mnt/external
```

Unmount it:

```bash
sudo umount /mnt/external
```

The example device `/dev/sdb1` is illustrative. Verify the actual device with `lsblk -f` before using mount commands.

# 🗁 Accessing Network Locations

Nautilus supports several network protocols through its location interface.

Common examples include:

* SMB for Windows-compatible network shares.
* SFTP for secure file transfer over SSH.
* FTP for file transfer where supported.
* WebDAV for remote file access.
* Other supported GVfs backends.

Press `Ctrl + L` and enter a network URI.

**SMB example:**

```text
smb://server-name/share-name
```

**SFTP example:**

```text
sftp://username@server-address/
```

**WebDAV example:**

```text
dav://server-address/path/
```

The required protocol support and authentication depend on the server and installed GVfs backends.

# 🗁 Understanding GVfs Integration

GVfs is the GNOME virtual filesystem layer used by GNOME applications to access local and remote resources.

It supports integration with:

* Network shares.
* Removable storage.
* Remote file systems.
* Virtual locations.
* Desktop file access services.

Some remote locations are exposed through user-session mount points, commonly under:

```text
/run/user/UID/gvfs/
```

Find the current user's UID:

```bash
id -u
```

Inspect available GVfs mounts:

```bash
gio mount -l
```

List the user's runtime directory:

```bash
ls "/run/user/$(id -u)/gvfs/"
```

The exact mount location depends on the GVfs backend and system configuration.

# 🗁 Opening Files with Applications

Nautilus integrates with desktop application associations.

Double-clicking a file normally opens it with the default application associated with its MIME type.

Examples:

| File type | Common application |
|---|---|
| `.pdf` | Document viewer |
| `.jpg` | Image viewer |
| `.png` | Image viewer |
| `.txt` | Text editor |
| `.html` | Web browser |
| `.mp4` | Video player |
| `.zip` | Archive manager |

You can also right-click a file and select Open With to choose another application.

From the terminal:

```bash
xdg-open ~/Documents/report.pdf
```

Open a URL using the default application:

```bash
xdg-open https://www.gnome.org/
```

# 🗁 Bookmarks and Frequently Used Locations

Nautilus supports bookmarks for frequently accessed directories.

To create a bookmark:

1. Navigate to the desired directory.
2. Open the application menu.
3. Select the bookmark option when available.

You can also use the keyboard shortcut:

```text
Ctrl + D
```

Bookmarks make it easier to access frequently used project directories, repositories, and shared folders.

# 🗁 Tabs and Multiple Windows

Nautilus supports multiple tabs and windows.

Open a new tab:

```text
Ctrl + T
```

Close the current tab:

```text
Ctrl + W
```

Open a new window:

```text
Ctrl + N
```

Switch between tabs using the tab navigation controls.

Tabs are useful when transferring files between directories because source and destination locations can remain open simultaneously.

# 🗁 File Preview and Thumbnail Display

Nautilus can display thumbnails for supported file types.

Examples include:

* Images.
* Videos.
* PDF documents.
* Other supported media.

Thumbnail generation depends on installed previewers, file formats, and desktop configuration.

For large directories, thumbnail generation can increase disk activity and consume additional memory.

If thumbnails are not displayed, check the file manager's preview settings and the installed thumbnailer packages.

# 🗁 Nautilus Configuration with dconf and gsettings

Some Nautilus preferences can be inspected and modified through GNOME configuration tools.

Check whether Nautilus-related schemas are available:

```bash
gsettings list-schemas | grep -i nautilus
```

List available keys for a schema:

```bash
gsettings list-keys org.gnome.nautilus.preferences
```

Read a preference:

```bash
gsettings get org.gnome.nautilus.preferences default-folder-viewer
```

The exact schema keys depend on the installed Nautilus version.

Reset an individual preference:

```bash
gsettings reset org.gnome.nautilus.preferences default-folder-viewer
```

Inspect Nautilus-related dconf settings:

```bash
dconf dump /org/gnome/nautilus/
```

Avoid changing undocumented settings without understanding their behavior.

# 🗁 Useful Nautilus Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + L` | Enter a location |
| `Ctrl + F` | Search |
| `Ctrl + H` | Show or hide hidden files |
| `Ctrl + T` | Open a new tab |
| `Ctrl + N` | Open a new window |
| `Ctrl + W` | Close the current tab or window |
| `Ctrl + D` | Bookmark the current location |
| `Ctrl + A` | Select all |
| `Ctrl + C` | Copy |
| `Ctrl + X` | Cut |
| `Ctrl + V` | Paste |
| `Ctrl + Shift + N` | Create a new folder |
| `F2` | Rename selected item |
| `Delete` | Move selected items to Trash |
| `Shift + Delete` | Permanently delete selected items |
| `Alt + Up` | Open parent directory |
| `Alt + Left` | Navigate backward |
| `Alt + Right` | Navigate forward |
| `Alt + Home` | Open home directory |

Shortcuts can vary slightly between Nautilus releases and desktop configurations.

# 🗁 Useful Nautilus Command-Line Options

Open the file manager:

```bash
nautilus
```

Open the home directory:

```bash
nautilus ~
```

Open a specific directory:

```bash
nautilus ~/Projects
```

Open a new window:

```bash
nautilus --new-window ~/Documents
```

Display command-line help:

```bash
nautilus --help
```

Check the installed version:

```bash
nautilus --version
```

Inspect the installed package:

```bash
apt policy nautilus
```

# 🗁 Installing and Updating GNOME Files

GNOME Files is normally installed as part of Ubuntu's desktop environment.

Check whether the package is installed:

```bash
dpkg -l nautilus
```

Install Nautilus if necessary:

```bash
sudo apt update
sudo apt install nautilus
```

Update installed packages:

```bash
sudo apt update
sudo apt upgrade
```

Reinstall Nautilus if its package files are damaged:

```bash
sudo apt install --reinstall nautilus
```

Reinstalling the package does not normally remove personal files stored in the user's home directory.

Avoid removing the default file manager from a working Ubuntu desktop unless you understand the desktop dependencies and replacement workflow.

# 🗁 Troubleshooting GNOME Files

Common problems include:

* Nautilus does not open.
* File manager windows become unresponsive.
* Network shares cannot be accessed.
* Removable devices do not appear.
* File thumbnails are missing.
* Search does not return expected results.
* File operations fail because of permissions.
* Files cannot be opened with the expected application.

Use the following troubleshooting methods.

**Check Nautilus version:**

```bash
nautilus --version
```

**Check whether Nautilus is running:**

```bash
pgrep -a nautilus
```

**Inspect Nautilus process information:**

```bash
ps -C nautilus -o pid,%cpu,%mem,etime,cmd
```

**Inspect user-session logs:**

```bash
journalctl --user -b
```

**Search for Nautilus-related messages:**

```bash
journalctl --user -b | grep -i nautilus
```

**Check filesystem permissions:**

```bash
ls -ld ~/Documents
```

**Check available disk space:**

```bash
df -h
```

These checks help distinguish application problems from filesystem, permission, storage, or network problems.

# 🗁 Restarting Nautilus

If Nautilus becomes unresponsive, close its windows and restart the application.

Terminate the current user's Nautilus process:

```bash
nautilus -q
```

Start it again:

```bash
nautilus
```

Alternatively, launch it in the background:

```bash
nautilus >/dev/null 2>&1 &
```

Restarting Nautilus does not restart GNOME Shell or log the user out.

# 🗁 Practical Lab: Manage a Development Project

**Objective:** Use Nautilus to organize a development workspace.

Create a project directory:

```bash
mkdir -p ~/Projects/web-app/{frontend,backend,docs,assets}
```

Open it:

```bash
nautilus ~/Projects/web-app
```

Perform the following operations:

1. Open the project directory.
2. Create a `README.md` file.
3. Create folders for frontend, backend, documentation, and assets.
4. Switch between grid and list views.
5. Show hidden files.
6. Bookmark the project directory.
7. Open multiple tabs.
8. Copy a document into the documentation directory.
9. Inspect the properties of the project directory.

# 🗁 Practical Lab: Work with File Permissions

**Objective:** Understand file ownership and permissions through Nautilus and the terminal.

Create a test file:

```bash
mkdir -p ~/file-manager-lab
touch ~/file-manager-lab/test.txt
```

Inspect its permissions:

```bash
ls -l ~/file-manager-lab/test.txt
```

Change permissions:

```bash
chmod 640 ~/file-manager-lab/test.txt
```

Inspect the result:

```bash
stat ~/file-manager-lab/test.txt
```

Open the directory in Nautilus:

```bash
nautilus ~/file-manager-lab
```

Compare the file properties with the terminal output.

# 🗁 Practical Lab: Access a Network Location

**Objective:** Connect to a remote file server through Nautilus.

1. Open GNOME Files.
2. Press `Ctrl + L`.
3. Enter a supported network URI.
4. Authenticate if required.
5. Browse the remote directory.
6. Open a file.
7. Copy a test file if write permissions are available.
8. Inspect active mounts using `gio mount -l`.

Example SFTP location:

```text
sftp://username@server-address/
```

Use an actual reachable server and valid credentials for this exercise.

# 🗁 Best Practices

* Keep project files organized in dedicated directories.
* Use bookmarks for frequently accessed locations.
* Verify file paths before deleting or moving important data.
* Understand Linux ownership and permission rules.
* Eject removable storage before disconnecting it.
* Use secure protocols such as SFTP for remote file access.
* Avoid running Nautilus as root for routine file management.
* Use command-line tools for advanced file operations.
* Keep sufficient free storage space for file transfers.
* Back up important data before performing large-scale filesystem changes.

# 🗁 Knowledge Check

1. What is GNOME Files commonly called?
2. Which command opens Nautilus from the terminal?
3. Which shortcut displays hidden files?
4. How can you enter a filesystem path directly?
5. What is the difference between copying and moving a file?
6. What does the `Ctrl + D` shortcut do in Nautilus?
7. What is GVfs used for?
8. Which command displays mounted filesystems?
9. How can you access an SFTP location through Nautilus?
10. What is the difference between file read permission and directory execute permission?
11. How can you restart Nautilus without restarting GNOME Shell?
12. Why should removable storage be safely unmounted before disconnecting?

# 🗁 Key Takeaways

* GNOME Files, also known as Nautilus, is Ubuntu's default GNOME file manager.
* It provides graphical access to files, directories, storage devices, and supported network locations.
* Nautilus integrates with Linux filesystem permissions and GNOME desktop services.
* GVfs enables access to supported remote and virtual filesystems.
* Keyboard shortcuts improve everyday file-management productivity.
* Terminal commands provide additional control over filesystem operations.
* File permissions, ownership, and mount states remain governed by the underlying Linux system.
* Nautilus can be restarted independently of GNOME Shell.

# 🗁 Further Reading

* GNOME Files Documentation: <https://help.gnome.org/users/gnome-help/stable/files.html>
* GNOME Files Source Code: <https://gitlab.gnome.org/GNOME/nautilus>
* GNOME Documentation: <https://help.gnome.org/>
* GVfs Source Code: <https://gitlab.gnome.org/GNOME/gvfs>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
* Linux `find` Manual: <https://man7.org/linux/man-pages/man1/find.1.html>
* Linux `mount` Manual: <https://man7.org/linux/man-pages/man8/mount.8.html>
