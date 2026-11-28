# Android File Transfer with ADB

Android Debug Bridge (ADB) provides commands for transferring files and directories between a development computer and an Android device.

File transfer is an essential part of Android development because developers frequently need to install APK files, collect application logs, copy test data, retrieve diagnostic files, and exchange resources with connected devices.

ADB provides two primary file-transfer commands:

* `adb push` transfers files from the development computer to an Android device.
* `adb pull` transfers files from an Android device to the development computer.

# 🗁 Understanding ADB File Transfer

ADB transfers files through the ADB client-server architecture.

The development computer initiates a transfer request, the ADB server manages the connection, and the device-side ADB daemon handles communication with the Android filesystem.

### 🖆 File transfer architecture

```mermaid
flowchart TD
    A[Development Computer] --> B[ADB Client]
    B --> C[ADB Server]
    C --> D[Android ADB Daemon]
    D --> E[Android Filesystem]
    E --> F[Destination File or Directory]
```

### 🖆 Transfer directions

| Command | Direction | Purpose |
|---|---|---|
| `adb push` | Computer → Android | Upload files |
| `adb pull` | Android → Computer | Download files |

### 🖆 Common transfer locations

| Location | Purpose |
|---|---|
| `/sdcard/` | Common shared-storage alias |
| `/storage/emulated/0/` | Primary user's emulated shared storage |
| `/data/local/tmp/` | Temporary files accessible to the shell user |
| `/data/data/` | Traditional private application data location |
| `/data/user/0/` | Private application data for user 0 |
| `/system/` | Android system files |

Access depends on Android permissions, application isolation, filesystem policies, and device configuration.

# 🗁 Using ADB Push

The `adb push` command copies files from the development computer to the Android device.

### 🖆 Basic syntax

```bash
adb push LOCAL_PATH REMOTE_PATH
```

* `LOCAL_PATH` identifies a file or directory on the development computer.
* `REMOTE_PATH` identifies the destination on the Android device.

### 🖆 Transfer a single file

```bash
adb push app.apk /sdcard/Download/
```

This copies `app.apk` into the device's Download directory.

### 🖆 Transfer a file with a new name

```bash
adb push config.json /sdcard/Download/device-config.json
```

The destination filename can differ from the original filename.

### 🖆 Transfer a directory

```bash
adb push assets/ /sdcard/Download/assets/
```

ADB transfers the directory and its contents recursively.

### 🖆 Transfer multiple files

```bash
adb push image.png document.pdf /sdcard/Download/
```

Multiple local source paths can be specified when the destination is a directory.

### 🖆 Transfer to temporary storage

```bash
adb push test-data.json /data/local/tmp/
```

`/data/local/tmp/` is commonly used for development and debugging files.

### 🖆 Push command workflow

```mermaid
flowchart TD
    A[Local File or Directory] --> B[Execute adb push]
    B --> C[ADB Client]
    C --> D[ADB Server]
    D --> E[Device ADB Daemon]
    E --> F[Write to Destination]
    F --> G[Transfer Completed]
```

# 🗁 Using ADB Pull

The `adb pull` command copies files from an Android device to the development computer.

### 🖆 Basic syntax

```bash
adb pull REMOTE_PATH LOCAL_PATH
```

* `REMOTE_PATH` identifies the source file or directory on Android.
* `LOCAL_PATH` identifies the destination on the development computer.

### 🖆 Download a single file

```bash
adb pull /sdcard/Download/report.txt .
```

The dot represents the current working directory on the development computer.

### 🖆 Download a file to a specific directory

```bash
adb pull /sdcard/Download/report.txt ./reports/
```

### 🖆 Download a directory

```bash
adb pull /sdcard/Download/logs/ ./android-logs/
```

ADB recursively copies the directory contents.

### 🖆 Download multiple files

```bash
adb pull /sdcard/Download/image.png /sdcard/Download/document.pdf ./downloads/
```

The destination must be a directory when multiple source files are provided.

### 🖆 Download temporary diagnostic files

```bash
adb pull /data/local/tmp/device-info.txt ./diagnostics/
```

### 🖆 Pull command workflow

```mermaid
flowchart TD
    A[Android File or Directory] --> B[Execute adb pull]
    B --> C[ADB Client]
    C --> D[ADB Server]
    D --> E[Device ADB Daemon]
    E --> F[Read Source]
    F --> G[Transfer to Computer]
    G --> H[Local Destination]
```

# 🗁 Selecting a Device for File Transfer

When multiple Android devices are connected, specify the target device using its serial number.

### 🖆 List connected devices

```bash
adb devices
```

### 🖆 Push to a specific device

```bash
adb -s DEVICE_SERIAL push app.apk /sdcard/Download/
```

### 🖆 Pull from a specific device

```bash
adb -s DEVICE_SERIAL pull /sdcard/Download/report.txt .
```

### 🖆 Select a USB device

```bash
adb -d push app.apk /sdcard/Download/
```

### 🖆 Select an emulator

```bash
adb -e pull /sdcard/Download/report.txt .
```

### 🖆 Device selection reference

| Option | Purpose |
|---|---|
| `-s SERIAL` | Select a device by serial number |
| `-d` | Select a USB device |
| `-e` | Select an emulator |

Explicit device selection prevents accidental transfers to the wrong device.

# 🗁 Working with Android Shared Storage

Android shared storage provides a location for user-accessible files such as documents, downloads, images, and media.

### 🖆 Inspect shared storage

```bash
adb shell ls -la /storage/emulated/0
```

### 🖆 Inspect the Download directory

```bash
adb shell ls -la /sdcard/Download
```

### 🖆 Create a directory

```bash
adb shell mkdir -p /sdcard/Download/test-data
```

### 🖆 Upload a file

```bash
adb push sample.json /sdcard/Download/test-data/
```

### 🖆 Verify the uploaded file

```bash
adb shell ls -l /sdcard/Download/test-data/
```

### 🖆 Download the file

```bash
adb pull /sdcard/Download/test-data/sample.json .
```

### 🖆 Shared-storage transfer workflow

```mermaid
flowchart TD
    A[Development Computer] --> B[adb push]
    B --> C[/storage/emulated/0]
    C --> D[Download Directory]
    D --> E[Verify with adb shell ls]
    E --> F[adb pull]
    F --> G[Development Computer]
```

# 🗁 Working with Temporary Device Storage

The `/data/local/tmp/` directory is commonly used to store temporary files during development and debugging.

It is generally accessible to the ADB shell user on standard development configurations.

### 🖆 Create a temporary directory

```bash
adb shell mkdir -p /data/local/tmp/test-files
```

### 🖆 Upload a file

```bash
adb push sample.txt /data/local/tmp/test-files/
```

### 🖆 Verify the file

```bash
adb shell ls -l /data/local/tmp/test-files/
```

### 🖆 Read the file

```bash
adb shell cat /data/local/tmp/test-files/sample.txt
```

### 🖆 Download the file

```bash
adb pull /data/local/tmp/test-files/sample.txt .
```

### 🖆 Remove temporary files

```bash
adb shell rm /data/local/tmp/test-files/sample.txt
```

### 🖆 Remove the temporary directory

```bash
adb shell rm -r /data/local/tmp/test-files
```

Temporary storage is useful for test scripts, diagnostic output, generated files, and development resources.

# 🗁 Transferring APK Files

APK files are Android application packages that contain compiled application code, resources, and metadata.

ADB supports transferring APK files to devices and installing them.

### 🖆 Upload an APK

```bash
adb push app-debug.apk /sdcard/Download/
```

### 🖆 Install an APK directly

```bash
adb install app-debug.apk
```

### 🖆 Install an APK from device storage

```bash
adb shell pm install /sdcard/Download/app-debug.apk
```

The device-side installation command requires the package file to be accessible to the shell and supported by the package manager.

### 🖆 Download an APK from a device

For an accessible package path:

```bash
adb shell pm path com.example.app
```

Example output:

```text
package:/data/app/~~example/base.apk
```

Use the returned path with `adb pull`:

```bash
adb pull /data/app/~~example/base.apk ./downloaded-app.apk
```

Package installation paths and access restrictions vary by Android version and package configuration.

### 🖆 APK transfer and installation workflow

```mermaid
flowchart TD
    A[APK on Development Computer] --> B{Transfer Method}
    B -->|Direct Installation| C[adb install]
    B -->|File Transfer| D[adb push]
    D --> E[APK on Device]
    E --> F[pm install]
    C --> G[Package Manager]
    F --> G
    G --> H[Application Installed]
```

# 🗁 Transferring Application Test Data

Developers frequently need to transfer JSON files, images, databases, and other test resources to Android devices.

### 🖆 Upload JSON test data

```bash
adb push users.json /sdcard/Download/test-data/
```

### 🖆 Upload an image

```bash
adb push sample-image.png /sdcard/Download/test-data/
```

### 🖆 Upload a SQLite database

```bash
adb push test-database.db /sdcard/Download/test-data/
```

### 🖆 Inspect transferred files

```bash
adb shell ls -lh /sdcard/Download/test-data/
```

### 🖆 Download generated test results

```bash
adb pull /sdcard/Download/test-results/ ./test-results/
```

### 🖆 Example development workflow

```mermaid
flowchart TD
    A[Prepare Test Resources] --> B[Upload with adb push]
    B --> C[Android Application]
    C --> D[Read Test Resources]
    D --> E[Execute Tests]
    E --> F[Generate Test Results]
    F --> G[Download with adb pull]
    G --> H[Analyze Results]
```

# 🗁 Transferring Application Private Data

Android isolates application data to prevent unauthorized access between applications.

An application's private data is commonly stored under:

```text
/data/user/0/PACKAGE_NAME/
```

The legacy or compatibility path may also appear as:

```text
/data/data/PACKAGE_NAME/
```

### 🖆 Inspect an application data directory

```bash
adb shell ls -la /data/user/0/com.example.app/
```

On a production device, this operation will generally fail for the ordinary ADB shell user because application data is protected.

### 🖆 Access private data in a debuggable application

For an application that permits debugging, `run-as` can execute commands under the application's UID.

```bash
adb shell run-as com.example.app pwd
```

### 🖆 List application private files

```bash
adb shell run-as com.example.app ls -la files
```

### 🖆 Read an application database

```bash
adb shell run-as com.example.app cat databases/app.db
```

For binary database files, use a transfer method that preserves the file contents rather than displaying them as terminal text.

### 🖆 Copy a private file to temporary storage

```bash
adb shell run-as com.example.app cp files/config.json /data/local/tmp/config.json
```

### 🖆 Pull the copied file

```bash
adb pull /data/local/tmp/config.json .
```

`run-as` generally requires the application to be debuggable and the package to be installed for the selected Android user.

### 🖆 Private-data access workflow

```mermaid
flowchart TD
    A[Application Private Data] --> B[ADB Shell]
    B --> C[run-as PACKAGE_NAME]
    C --> D{Debuggable Application?}
    D -->|No| E[Access Denied]
    D -->|Yes| F[Execute as Application UID]
    F --> G[Copy Accessible File]
    G --> H[Pull File to Computer]
```

# 🗁 Using ADB Sync

The `adb sync` command synchronizes files from designated local Android build directories to corresponding device locations.

It is primarily used in Android platform development and system-image deployment workflows.

### 🖆 Basic syntax

```bash
adb sync [DIRECTORY]
```

### 🖆 Synchronize system files

```bash
adb sync system
```

### 🖆 Synchronize vendor files

```bash
adb sync vendor
```

### 🖆 Synchronize product files

```bash
adb sync product
```

### 🖆 Synchronize all supported directories

```bash
adb sync
```

ADB sync behavior depends on the local build output structure, device configuration, permissions, and supported partition operations.

It is not a general-purpose replacement for `adb push` when copying arbitrary application files.

# 🗁 File Transfer Options and Performance

ADB provides options that can influence file-transfer behavior.

### 🖆 Display push command help

```bash
adb push --help
```

### 🖆 Display pull command help

```bash
adb pull --help
```

### 🖆 Display ADB command help

```bash
adb help
```

### 🖆 Compression

Some ADB versions support compression options for file transfer.

Check the installed ADB version's help output before using version-specific options.

### 🖆 Inspect transfer output

ADB normally displays transfer progress, including the number of transferred files and the transfer rate.

Example:

```text
app.apk: 1 file pushed, 0 skipped. 25.4 MB/s
```

The displayed speed depends on USB transport, network conditions, file size, device performance, and ADB implementation.

# 🗁 File Transfer Troubleshooting

ADB file-transfer failures can result from incorrect paths, insufficient permissions, device connection problems, or filesystem restrictions.

### 🖆 Device not detected

Check the connection:

```bash
adb devices -l
```

Restart the ADB server if necessary:

```bash
adb kill-server
adb start-server
```

### 🖆 Remote directory does not exist

Create the destination directory:

```bash
adb shell mkdir -p /sdcard/Download/test-data/
```

Retry the transfer:

```bash
adb push sample.json /sdcard/Download/test-data/
```

### 🖆 Permission denied

Inspect directory permissions:

```bash
adb shell ls -ld /data/local/tmp/
```

Check the current shell identity:

```bash
adb shell id
```

Use an accessible destination such as:

```text
/data/local/tmp/
```

or:

```text
/sdcard/Download/
```

### 🖆 Cannot access application private data

Check whether the application is debuggable:

```bash
adb shell run-as com.example.app id
```

If `run-as` reports that the package is not debuggable, ordinary application-private data access is unavailable through this method.

### 🖆 File not found

Verify the source path:

```bash
adb shell ls -l /sdcard/Download/
```

For local files, verify the development computer's working directory:

```bash
pwd
ls -l
```

### 🖆 Transfer appears incomplete

Check the destination file:

```bash
adb shell ls -lh /sdcard/Download/app.apk
```

Compare the source and destination file sizes.

For stronger integrity verification, calculate checksums on both systems when compatible checksum utilities are available.

### 🖆 Troubleshooting workflow

```mermaid
flowchart TD
    A[File Transfer Failure] --> B[Check Device Connection]
    B --> C[Verify Source Path]
    C --> D[Verify Destination Path]
    D --> E[Inspect Permissions]
    E --> F[Retry Transfer]
    F --> G{Transfer Successful?}
    G -->|Yes| H[Verify File]
    G -->|No| I[Inspect Error Output]
    I --> J[Apply Corrective Action]
```

# 🗁 Practical Exercises

### 🖆 Exercise: Transfer a file to Android

1. Create a file named `hello.txt` on your development computer.
2. Connect an Android device.
3. Create a destination directory under `/sdcard/Download/`.
4. Transfer the file using `adb push`.
5. Verify the file using `adb shell ls`.
6. Read its contents using `adb shell cat`.

Example:

```bash
adb shell mkdir -p /sdcard/Download/adb-lab
adb push hello.txt /sdcard/Download/adb-lab/
adb shell cat /sdcard/Download/adb-lab/hello.txt
```

### 🖆 Exercise: Download a file from Android

1. Create a test file in shared storage.
2. Download it using `adb pull`.
3. Verify the downloaded file on your computer.
4. Compare the original and downloaded file sizes.

### 🖆 Exercise: Transfer a directory

1. Create a directory containing multiple files.
2. Upload the complete directory using `adb push`.
3. Inspect its contents on Android.
4. Download the directory using `adb pull`.
5. Compare the local and downloaded directory structures.

### 🖆 Exercise: Transfer files between multiple devices

1. Connect two Android devices.
2. List their serial numbers using `adb devices`.
3. Upload a file to the first device using `-s`.
4. Upload the same file to the second device.
5. Download a file from each device.
6. Verify that each operation targets the intended device.

### 🖆 Exercise: Transfer application test data

1. Prepare a JSON file containing sample application data.
2. Upload it to `/sdcard/Download/test-data/`.
3. Read the file from an Android application that has appropriate storage access.
4. Generate a test result file.
5. Download the result to your development computer.

### 🖆 Exercise: Retrieve debuggable application data

1. Install a debuggable application.
2. Create a test file inside its private files directory.
3. Execute `run-as` for the package.
4. Copy the test file to `/data/local/tmp/`.
5. Download the copied file using `adb pull`.

# 🗁 Key Takeaways

* `adb push` transfers files from a computer to Android.
* `adb pull` transfers files from Android to a computer.
* ADB supports transferring individual files and complete directories.
* `-s`, `-d`, and `-e` help select the intended target device.
* Shared storage is useful for user-accessible development resources.
* `/data/local/tmp/` is commonly used for temporary debugging files.
* APK files can be transferred and installed through ADB.
* Android application-private data is protected by application sandboxing.
* `run-as` provides access to eligible debuggable applications under their application UID.
* `adb sync` is intended for Android platform build synchronization.
* Successful transfers should be verified at the destination.

# 🗁 Knowledge Check

1. What is the difference between `adb push` and `adb pull`?
2. How can you transfer a complete directory?
3. How do you select a specific Android device for file transfer?
4. What is the purpose of `/data/local/tmp/`?
5. How can you transfer an APK to Android?
6. How can you discover the installed APK path of an application?
7. Why is application-private data protected?
8. What is the purpose of `run-as`?
9. What is the difference between `adb sync` and `adb push`?
10. How can you verify that a transferred file exists on Android?
11. What should you inspect when a transfer fails with `Permission denied`?
12. How can you retrieve a file from a debuggable application's private directory?

**You are ready to move on when:** you can transfer files and directories in both directions, select the correct target device, work with Android storage locations, retrieve data from debuggable applications, and troubleshoot common transfer failures.
