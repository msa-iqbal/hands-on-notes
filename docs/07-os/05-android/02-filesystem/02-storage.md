# Android Storage

Android storage is the system used to persist application data, user files, media content, system configuration, and temporary information.

Android provides multiple storage mechanisms with different access rules, security boundaries, and lifecycle characteristics.

Understanding these mechanisms is important when developing Android applications, managing device storage, troubleshooting storage problems, and designing secure data-handling workflows.

# 🗁 Android Storage Architecture

Android storage can be divided into several major categories:

* Internal application storage.
* App-specific external storage.
* Shared storage.
* Removable storage.
* System storage.
* Temporary cache storage.

Each category serves a different purpose.

### 🖆 Storage architecture

```mermaid
flowchart TD
    A[Android Storage] --> B[Internal Storage]
    A --> C[External Storage]
    A --> D[System Storage]

    B --> E[Private App Data]
    B --> F[Databases and Preferences]

    C --> G[App-Specific External Files]
    C --> H[Shared Media]
    C --> I[Documents and Downloads]
    C --> J[Removable Storage]

    D --> K[System Partitions]
    D --> L[System Configuration]
```

### 🖆 Storage selection

| Storage type | Intended use | Typical access |
|---|---|---|
| Internal storage | Private application data | Owning application |
| App-specific external storage | Application-related files | Owning application |
| Shared storage | User-accessible media and documents | Through approved storage APIs |
| Cache storage | Temporary application data | Owning application |
| System storage | Android operating system components | System-controlled access |

# 🗁 Internal Storage

Internal storage is the private storage area allocated to an application.

Android normally prevents other applications from accessing these files directly.

Internal storage is appropriate for information that should remain private to the application.

### 🖆 Common use cases

* Application configuration.
* User preferences.
* Private documents.
* Authentication-related application state.
* Local databases.
* Application-generated files.

### 🖆 Internal storage directory

An application's internal data directory commonly follows this pattern:

```text
/data/user/0/<package-name>/
```

For example:

```text
/data/user/0/com.example.notes/
```

The application may have directories such as:

```text
com.example.notes/
├── cache/
├── code_cache/
├── databases/
├── files/
├── no_backup/
└── shared_prefs/
```

The exact layout depends on the application and Android version.

### 🖆 Writing a file

Android applications can use `filesDir` to access their private files directory.

```kotlin
val file = File(filesDir, "notes.txt")

file.writeText("Learning Android storage")
```

### 🖆 Reading a file

```kotlin
val file = File(filesDir, "notes.txt")

if (file.exists()) {
    val content = file.readText()
    println(content)
}
```

### 🖆 Deleting a file

```kotlin
val file = File(filesDir, "notes.txt")

if (file.exists()) {
    file.delete()
}
```

### 🖆 Internal storage characteristics

* Private to the application by default.
* Does not require general storage permission.
* Removed when the application is uninstalled.
* Suitable for sensitive application data.
* Available through Android application APIs.

# 🗁 App-Specific External Storage

App-specific external storage provides a location for application files on external storage volumes.

Despite its name, this storage may reside on built-in device storage rather than a removable SD card.

It is designed for files associated with a particular application.

### 🖆 Common use cases

* Downloaded application resources.
* Exported application files.
* Large media files.
* Application-generated documents.
* Files that do not need to remain after application removal.

### 🖆 Accessing app-specific external storage

```kotlin
val directory = getExternalFilesDir(null)

val file = File(directory, "document.txt")

file.writeText("App-specific external storage")
```

The returned directory is managed by Android.

### 🖆 Accessing a specific media directory

```kotlin
val picturesDirectory = getExternalFilesDir(
    Environment.DIRECTORY_PICTURES
)

val imageFile = File(
    picturesDirectory,
    "photo.jpg"
)
```

### 🖆 App-specific external storage characteristics

* Associated with one application.
* Usually removed when the application is uninstalled.
* May become unavailable when its storage volume is removed.
* Does not generally require broad shared-storage permissions.
* Suitable for application-specific files that may be larger than private internal files.

# 🗁 Shared Storage

Shared storage provides locations for content that users may want to access across applications.

Examples include:

* Photos.
* Videos.
* Music.
* Documents.
* Downloaded files.

Modern Android applications should use platform storage APIs instead of assuming unrestricted access to shared filesystem paths.

### 🖆 Shared storage categories

| Category | Typical content |
|---|---|
| Images | Photos, screenshots, and generated images |
| Video | Recorded and downloaded videos |
| Audio | Music and audio recordings |
| Downloads | User-downloaded files |
| Documents | PDFs, text files, and office documents |

### 🖆 Shared storage access mechanisms

Android provides several mechanisms for accessing shared storage:

* MediaStore.
* Storage Access Framework.
* ContentResolver.
* Content URIs.

### 🖆 Storage access architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Storage API]
    B --> C{Content Type}
    C -->|Images, Audio, Video| D[MediaStore]
    C -->|User-Selected Files| E[Storage Access Framework]
    D --> F[ContentResolver]
    E --> F
    F --> G[Shared Storage Provider]
    G --> H[Selected or Authorized Content]
```

# 🗁 MediaStore

MediaStore is an Android system provider that manages and exposes indexed media content.

Applications can use MediaStore to discover, read, and create media files according to applicable permissions and access rules.

### 🖆 MediaStore collections

Important collections include:

* `MediaStore.Images`
* `MediaStore.Video`
* `MediaStore.Audio`
* `MediaStore.Downloads`

### 🖆 Querying images

Applications can query images using `ContentResolver`.

```kotlin
val collection = MediaStore.Images.Media.EXTERNAL_CONTENT_URI

val projection = arrayOf(
    MediaStore.Images.Media._ID,
    MediaStore.Images.Media.DISPLAY_NAME
)

contentResolver.query(
    collection,
    projection,
    null,
    null,
    "${MediaStore.Images.Media.DATE_ADDED} DESC"
)?.use { cursor ->
    val idColumn = cursor.getColumnIndexOrThrow(
        MediaStore.Images.Media._ID
    )

    val nameColumn = cursor.getColumnIndexOrThrow(
        MediaStore.Images.Media.DISPLAY_NAME
    )

    while (cursor.moveToNext()) {
        val id = cursor.getLong(idColumn)
        val name = cursor.getString(nameColumn)

        println("$id: $name")
    }
}
```

Access to media owned by other applications depends on Android version, media permissions, and the user's granted access.

### 🖆 Inserting an image

An application can create an image using MediaStore.

```kotlin
val values = ContentValues().apply {
    put(
        MediaStore.Images.Media.DISPLAY_NAME,
        "example.jpg"
    )

    put(
        MediaStore.Images.Media.MIME_TYPE,
        "image/jpeg"
    )

    put(
        MediaStore.Images.Media.RELATIVE_PATH,
        Environment.DIRECTORY_PICTURES + "/MyApp"
    )
}

val uri = contentResolver.insert(
    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
    values
)
```

The returned URI identifies the created media item when the insertion succeeds.

# 🗁 Storage Access Framework

The Storage Access Framework (SAF) allows users to select documents and directories through system-provided interfaces.

Applications can request access without requiring unrestricted filesystem access.

### 🖆 SAF capabilities

* Open an existing document.
* Create a new document.
* Select a directory.
* Access selected content through a URI.
* Persist access permissions when supported.

### 🖆 SAF workflow

```mermaid
flowchart TD
    A[Application Requests File Access] --> B[Launch System Picker]
    B --> C[User Selects Document]
    C --> D[Android Returns Content URI]
    D --> E[Application Receives URI Permission]
    E --> F[ContentResolver Opens Document]
```

### 🖆 Opening a document

Using the Activity Result API:

```kotlin
private val openDocument =
    registerForActivityResult(
        ActivityResultContracts.OpenDocument()
    ) { uri ->
        uri?.let {
            contentResolver.openInputStream(it)?.use { input ->
                val content = input.bufferedReader().readText()
                println(content)
            }
        }
    }

fun selectDocument() {
    openDocument.launch(arrayOf("text/plain"))
}
```

### 🖆 Creating a document

```kotlin
private val createDocument =
    registerForActivityResult(
        ActivityResultContracts.CreateDocument("text/plain")
    ) { uri ->
        uri?.let {
            contentResolver.openOutputStream(it)?.use { output ->
                output.write(
                    "Created using Android SAF".toByteArray()
                )
            }
        }
    }

fun createTextDocument() {
    createDocument.launch("example.txt")
}
```

# 🗁 Storage Permissions

Android uses a permission model to control access to protected storage resources.

Permission requirements depend on the type of content, Android version, target SDK, and access mechanism.

### 🖆 Important storage permissions

| Permission | Purpose |
|---|---|
| `READ_MEDIA_IMAGES` | Read images created by other applications on supported Android versions |
| `READ_MEDIA_VIDEO` | Read videos created by other applications on supported Android versions |
| `READ_MEDIA_AUDIO` | Read audio created by other applications on supported Android versions |
| `READ_EXTERNAL_STORAGE` | Legacy shared-storage read permission |
| `WRITE_EXTERNAL_STORAGE` | Legacy shared-storage write permission |

Android 13 introduced granular media permissions for accessing images, videos, and audio created by other applications.

Android 14 introduced additional controls for selected photo and video access.

Legacy storage permissions have different behavior depending on the Android version and target SDK.

### 🖆 Declaring permissions

Permissions are declared in `AndroidManifest.xml`.

```xml
<uses-permission
    android:name="android.permission.READ_MEDIA_IMAGES" />

<uses-permission
    android:name="android.permission.READ_MEDIA_VIDEO" />
```

### 🖆 Requesting runtime permission

For supported Android versions, applications can request media permissions through the Activity Result API.

```kotlin
private val requestImagePermission =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        if (granted) {
            println("Image access granted")
        } else {
            println("Image access not granted")
        }
    }

fun requestImagesAccess() {
    requestImagePermission.launch(
        Manifest.permission.READ_MEDIA_IMAGES
    )
}
```

The application should select the appropriate permission based on its supported Android versions and actual storage requirements.

# 🗁 Cache Storage

Cache storage contains temporary files that an application can recreate when needed.

Android may remove cache files when storage space is low.

Applications should not use cache storage for information that must remain permanently available.

### 🖆 Internal cache

The internal cache directory is accessed through `cacheDir`.

```kotlin
val cacheFile = File(
    cacheDir,
    "temporary-data.txt"
)

cacheFile.writeText("Temporary content")
```

### 🖆 External cache

The external cache directory is accessed through `externalCacheDir`.

```kotlin
val externalCache = externalCacheDir

externalCache?.let {
    val file = File(it, "temporary-data.txt")
    file.writeText("External temporary content")
}
```

### 🖆 Cache storage characteristics

* Intended for temporary data.
* Can be deleted by Android under storage pressure.
* Usually removed when the application is uninstalled.
* Should not contain the only copy of important user information.

# 🗁 Storage Lifecycle

Storage lifecycle describes how stored information behaves during application and device lifecycle events.

### 🖆 Application uninstall behavior

| Storage location | Typical behavior after uninstall |
|---|---|
| Internal application files | Removed |
| Internal application databases | Removed |
| Internal cache | Removed |
| App-specific external files | Removed |
| App-specific external cache | Removed |
| Shared media created by the application | Usually remains |
| User-selected documents outside app-specific storage | Usually remains |

Shared content is not automatically treated as application-private data.

### 🖆 Application lifecycle and storage

```mermaid
flowchart TD
    A[Application Installed] --> B[Application Creates Data]
    B --> C[Data Stored]
    C --> D{Application Uninstalled?}
    D -->|No| E[Data Remains Available]
    E --> B
    D -->|Yes| F[App-Specific Data Removed]
    F --> G[Shared User Content Usually Remains]
```

# 🗁 Storage Encryption

Android uses encryption to protect stored information against unauthorized access.

Modern Android devices commonly use file-based encryption.

### 🖆 File-based encryption

File-based encryption (FBE) allows different files and directories to be encrypted with separate keys.

It supports different data availability states.

Important concepts include:

* Device Encrypted (DE) storage.
* Credential Encrypted (CE) storage.

### 🖆 Device Encrypted storage

Device Encrypted storage is available during the Direct Boot phase after the device starts, before the user unlocks it.

It supports components that need access to limited data before the first unlock.

### 🖆 Credential Encrypted storage

Credential Encrypted storage becomes available after the user unlocks the device.

It is commonly used for application-private user data.

### 🖆 Encryption architecture

```mermaid
flowchart TD
    A[Android File-Based Encryption] --> B[Device Encrypted Storage]
    A --> C[Credential Encrypted Storage]

    B --> D[Available After Boot]
    C --> E[Available After User Unlock]
```

# 🗁 Managing Storage Space

Applications should manage storage efficiently to avoid consuming unnecessary device capacity.

### 🖆 Inspect available space

Android applications can inspect storage capacity using `StatFs`.

```kotlin
val stat = StatFs(filesDir.path)

val totalBytes = stat.totalBytes
val availableBytes = stat.availableBytes
val freeBytes = stat.freeBytes

println("Total: $totalBytes")
println("Available: $availableBytes")
println("Free: $freeBytes")
```

### 🖆 Clear application cache

Applications can remove their own temporary cache files.

```kotlin
cacheDir.listFiles()?.forEach { file ->
    file.deleteRecursively()
}
```

### 🖆 Storage management practices

* Remove obsolete cache files.
* Avoid storing duplicate media.
* Compress large application resources where appropriate.
* Stream large files instead of loading everything into memory.
* Use app-specific storage for application-owned files.
* Use shared storage APIs for user-facing content.
* Provide users with clear information about storage consumption.

# 🗁 ADB Storage Inspection

ADB provides commands for examining Android device storage.

### 🖆 Inspect filesystem capacity

```bash
adb shell df -h
```

### 🖆 Inspect storage directories

```bash
adb shell ls -la /storage
```

### 🖆 Inspect emulated storage

```bash
adb shell ls -la /storage/emulated/0
```

### 🖆 Inspect application package information

```bash
adb shell pm list packages
```

### 🖆 Inspect application storage information

```bash
adb shell dumpsys diskstats
```

The available information depends on Android version and device configuration.

### 🖆 Inspect application data using ADB

On a production device, the shell user normally cannot access another application's private data directory.

For a debuggable application, `run-as` can execute commands under the application's UID.

```bash
adb shell run-as com.example.notes pwd
```

Inspect the application's private files:

```bash
adb shell run-as com.example.notes ls -la files
```

This requires the package to be debuggable and installed on the device.

# 🗁 Practical Exercises

### 🖆 Exercise: Create an internal storage file

1. Create an Android application.
2. Write a text file using `filesDir`.
3. Read the file.
4. Display its contents.
5. Delete the file.

### 🖆 Exercise: Create an app-specific external file

1. Access `getExternalFilesDir()`.
2. Create a directory for application documents.
3. Write a file.
4. Inspect the resulting directory using ADB.
5. Compare it with internal application storage.

### 🖆 Exercise: Explore MediaStore

1. Create a simple image-management application.
2. Insert an image using MediaStore.
3. Query image metadata.
4. Retrieve the image URI.
5. Display the image in the application.

### 🖆 Exercise: Use the Storage Access Framework

1. Create a document-selection action.
2. Launch the system document picker.
3. Select a text document.
4. Read its contents using `ContentResolver`.
5. Create a new document using `CreateDocument`.

### 🖆 Exercise: Inspect storage capacity

Run the following commands:

```bash
adb shell df -h
adb shell dumpsys diskstats
adb shell ls -la /storage
```

Compare the available storage information and identify the primary user-accessible storage location.

# 🗁 Key Takeaways

* Android provides internal, app-specific external, shared, and cache storage.
* Internal storage is private to the owning application by default.
* App-specific external storage is intended for application-owned files.
* Shared storage contains user-accessible content.
* MediaStore provides structured access to shared media.
* The Storage Access Framework enables user-selected document access.
* Storage permission requirements depend on Android version and access method.
* Scoped storage restricts broad access to shared files.
* Cache storage is temporary and may be removed by Android.
* File-based encryption protects application and user data.
* ADB can inspect storage capacity, directories, and filesystem information.

# 🗁 Knowledge Check

1. What is the purpose of Android internal storage?
2. What is app-specific external storage?
3. How does shared storage differ from application-private storage?
4. What is the role of MediaStore?
5. What problem does the Storage Access Framework solve?
6. What are content URIs?
7. Which Android version introduced granular media permissions?
8. What is the purpose of cache storage?
9. What happens to app-specific files when an application is uninstalled?
10. What is the difference between Device Encrypted and Credential Encrypted storage?
11. How can an Android application inspect available storage capacity?
12. Which ADB command displays filesystem capacity?

**You are ready to move on when:** you can select the appropriate Android storage mechanism for different application requirements, implement file access using Android storage APIs, understand storage permissions, and inspect device storage using ADB.
