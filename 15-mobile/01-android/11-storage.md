# Android Storage

Android storage refers to the mechanisms an application uses to save, retrieve, organize, and manage data.

Applications need storage for different types of information, including:

* User preferences.
* Authentication-related application state.
* Images and documents.
* Downloaded files.
* Application databases.
* Cached content.
* Offline application data.
* Temporary files.

Android provides several storage mechanisms, each designed for different use cases.

Choosing the correct storage mechanism is important for application performance, data security, maintainability, and user privacy.

# 🗁 Android Storage Overview

Android provides several storage options.

| Storage mechanism | Primary purpose |
|---|---|
| DataStore | Store small application preferences and typed data |
| SharedPreferences | Legacy key-value preference storage |
| Room | Structured relational database storage |
| SQLite | Relational database engine |
| Internal storage | Store private application files |
| App-specific external storage | Store application files on external storage |
| MediaStore | Manage shared media files |
| Storage Access Framework | Access user-selected documents and files |
| Cache storage | Store temporary application data |
| Cloud storage | Store data remotely |

# 🗁 Android Storage Architecture

Different storage mechanisms serve different application requirements.

```mermaid
flowchart TD
    A["Android Application"] --> B["Storage Layer"]
    B --> C["Preferences"]
    B --> D["Database"]
    B --> E["Files"]
    B --> F["Media"]
    B --> G["Temporary Cache"]
    B --> H["Remote Storage"]
    C --> I["DataStore"]
    C --> J["SharedPreferences"]
    D --> K["Room / SQLite"]
    E --> L["Internal Storage"]
    E --> M["App-Specific External Storage"]
    F --> N["MediaStore"]
    F --> O["Storage Access Framework"]
    G --> P["Cache Directory"]
    H --> Q["Cloud / Backend API"]
```

# 🗁 Choosing the Right Storage

Select a storage mechanism according to the data's structure, lifetime, and access requirements.

| Requirement | Recommended storage |
|---|---|
| Theme preference | DataStore |
| Application settings | DataStore |
| Structured records | Room |
| Large private documents | Internal or app-specific external storage |
| User-selected documents | Storage Access Framework |
| Shared images and videos | MediaStore |
| Temporary downloaded data | Cache directory |
| Data synchronized across devices | Backend or cloud storage |

Do not store every type of application data in one storage mechanism.

# 🗁 Application-Specific Storage

Android provides application-specific storage locations.

These locations are associated with the application and are generally inaccessible to other applications without an explicit sharing mechanism.

Common locations include:

* Internal files directory.
* Internal cache directory.
* App-specific external files directory.
* App-specific external cache directory.
* Database directory.
* Shared preferences directory.

# 🗁 Internal Storage

Internal storage is used for files that belong privately to an application.

Typical use cases include:

* Application configuration files.
* Private downloaded content.
* Sensitive application documents.
* Internal application data.

Files stored in internal application storage are not normally accessible to other applications.

Example:

```kotlin
val file = File(filesDir, "user-data.txt")

file.writeText("Hello Android")
```

Read the file:

```kotlin
val file = File(filesDir, "user-data.txt")

if (file.exists()) {
    val content = file.readText()
}
```

Required import:

```kotlin
import java.io.File
```

`filesDir` refers to the application's internal files directory.

# 🗁 Internal Storage Directory

The application can inspect its internal storage location.

```kotlin
val directory = filesDir

Log.d("Storage", directory.absolutePath)
```

A typical path looks like:

```text
/data/user/0/com.example.myapp/files/
```

The actual path may differ depending on the device and Android environment.

# 🗁 Writing Files with FileOutputStream

Android provides file APIs for writing data.

Example:

```kotlin
val fileName = "notes.txt"

openFileOutput(fileName, MODE_PRIVATE).use { output ->

    output.write("Android storage example".toByteArray())
}
```

Read the file:

```kotlin
openFileInput("notes.txt").bufferedReader().use { reader ->

    val content = reader.readText()
}
```

`MODE_PRIVATE` makes the file private to the application.

Avoid using deprecated shared file modes that expose application data to other applications.

# 🗁 File Management Operations

Common file operations include:

**Create a file**

```kotlin
val file = File(filesDir, "example.txt")

file.createNewFile()
```

**Write content**

```kotlin
file.writeText("Sample content")
```

**Append content**

```kotlin
file.appendText("\nAdditional content")
```

**Read content**

```kotlin
val content = file.readText()
```

**Delete a file**

```kotlin
file.delete()
```

**Check whether a file exists**

```kotlin
if (file.exists()) {
    Log.d("Storage", "File exists")
}
```

Perform file operations that may take significant time away from the main thread.

# 🗁 App-Specific External Storage

Android also provides app-specific directories on external storage volumes.

These directories are useful for application files that do not necessarily need the same storage characteristics as private internal files.

Example:

```kotlin
val directory = getExternalFilesDir(null)

if (directory != null) {
    val file = File(directory, "report.txt")
    file.writeText("Application report")
}
```

The returned directory can be `null` when the storage volume is unavailable.

For a specific file category:

```kotlin
val picturesDirectory =
    getExternalFilesDir(Environment.DIRECTORY_PICTURES)
```

Common directory types include:

* `DIRECTORY_PICTURES`
* `DIRECTORY_MOVIES`
* `DIRECTORY_MUSIC`
* `DIRECTORY_DOCUMENTS`
* `DIRECTORY_DOWNLOADS`

App-specific external files are generally removed when the application is uninstalled.

# 🗁 Internal vs External App-Specific Storage

| Feature | Internal storage | App-specific external storage |
|---|---|---|
| Privacy | Private to application | App-specific |
| Storage location | Internal application directory | External storage volume |
| Availability | Normally available | Depends on storage volume |
| Uninstall behavior | Removed | Removed |
| Typical usage | Private application files | Larger application files |

The term external storage does not necessarily mean a removable SD card. It can refer to shared device storage.

# 🗁 Cache Storage

Cache storage is intended for temporary data.

Examples include:

* Downloaded thumbnails.
* Temporary images.
* Generated previews.
* Intermediate processing files.
* Temporary network responses.

Internal cache directory:

```kotlin
val cacheDirectory = cacheDir
```

Create a cache file:

```kotlin
val file = File(cacheDir, "temporary-data.txt")

file.writeText("Temporary content")
```

External app-specific cache:

```kotlin
val externalCache = externalCacheDir
```

Android may remove cache files when storage space is needed.

Therefore:

* Do not store important information exclusively in cache.
* Recreate cache data when necessary.
* Avoid assuming cached files will always exist.
* Remove unnecessary temporary files.

# 🗁 Cache vs Persistent Storage

| Feature | Cache | Persistent application files |
|---|---|---|
| Purpose | Temporary data | Data that should remain available |
| System cleanup | May be removed | Normally retained |
| Suitable for important records | No | Yes |
| Recovery | Regenerate or download | Preserve and manage |

# 🗁 Shared Storage

Shared storage allows users and applications to access content that may be available outside one application's private storage.

Examples include:

* Photos.
* Videos.
* Audio.
* Documents.
* Downloaded files.

Modern Android restricts direct access to shared storage through scoped storage.

Applications should use the appropriate Android storage APIs instead of assuming unrestricted filesystem access.

# 🗁 Scoped Storage

Scoped storage is Android's storage access model that limits broad access to shared device storage.

It improves user privacy by restricting applications to:

* Their own application-specific storage.
* Media items they are authorized to access.
* Files selected by users through supported document APIs.
* Other explicitly authorized storage locations.

Scoped storage has been enforced for modern target SDK versions.

Avoid requesting broad storage access when a narrower API can accomplish the task.

# 🗁 Storage Access Framework

The Storage Access Framework (SAF) allows users to select documents and directories through the system file picker.

It is suitable for:

* Importing documents.
* Exporting files.
* Opening user-selected files.
* Saving generated reports.
* Accessing cloud-backed document providers.

The application does not need broad filesystem access to work with user-selected documents.

# 🗁 Opening a Document

Use `ActivityResultContracts.OpenDocument`.

Example:

```kotlin
private val openDocumentLauncher =
    registerForActivityResult(
        ActivityResultContracts.OpenDocument()
    ) { uri ->

        uri?.let {
            contentResolver.openInputStream(it)?.use { input ->
                val content = input.bufferedReader().readText()
            }
        }
    }
```

Launch the picker:

```kotlin
openDocumentLauncher.launch(arrayOf("text/plain"))
```

This example opens a text document.

Other MIME types can be used according to the application's requirements.

# 🗁 Creating a Document

Use `ActivityResultContracts.CreateDocument` to allow users to choose where a file should be saved.

Example:

```kotlin
private val createDocumentLauncher =
    registerForActivityResult(
        ActivityResultContracts.CreateDocument("text/plain")
    ) { uri ->

        uri?.let {
            contentResolver.openOutputStream(it)?.use { output ->
                output.write("Generated report".toByteArray())
            }
        }
    }
```

Launch:

```kotlin
createDocumentLauncher.launch("report.txt")
```

The returned URI represents the selected document.

# 🗁 Persisting URI Permissions

Some document picker operations provide temporary access to a selected URI.

When supported by the returned Intent flags, the application can persist access permission.

Example:

```kotlin
val flags = resultIntent.flags and (
    Intent.FLAG_GRANT_READ_URI_PERMISSION or
    Intent.FLAG_GRANT_WRITE_URI_PERMISSION
)

contentResolver.takePersistableUriPermission(uri, flags)
```

Persisted permissions allow an application to access the selected document again after the original picker interaction.

Only persist permissions that the provider actually granted.

# 🗁 MediaStore

MediaStore provides structured access to shared media collections.

Common collections include:

* Images.
* Videos.
* Audio.

MediaStore is the recommended API for managing media that should appear in shared device collections.

# 🗁 Saving an Image with MediaStore

Example:

```kotlin
val values = ContentValues().apply {
    put(MediaStore.Images.Media.DISPLAY_NAME, "photo.jpg")
    put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg")
    put(
        MediaStore.Images.Media.RELATIVE_PATH,
        Environment.DIRECTORY_PICTURES + "/MyApp"
    )
}

val uri = contentResolver.insert(
    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
    values
)

uri?.let {
    contentResolver.openOutputStream(it)?.use { output ->
        output.write(imageBytes)
    }
}
```

Required imports:

```kotlin
import android.content.ContentValues
import android.os.Environment
import android.provider.MediaStore
```

The application should handle insertion and writing failures appropriately, including removing an incomplete media item if necessary.

# 🗁 Reading Shared Media

Use MediaStore queries to retrieve shared media.

Example:

```kotlin
val projection = arrayOf(
    MediaStore.Images.Media._ID,
    MediaStore.Images.Media.DISPLAY_NAME
)

contentResolver.query(
    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
    projection,
    null,
    null,
    "${MediaStore.Images.Media.DATE_ADDED} DESC"
)?.use { cursor ->

    val idColumn =
        cursor.getColumnIndexOrThrow(MediaStore.Images.Media._ID)

    val nameColumn =
        cursor.getColumnIndexOrThrow(MediaStore.Images.Media.DISPLAY_NAME)

    while (cursor.moveToNext()) {

        val id = cursor.getLong(idColumn)
        val name = cursor.getString(nameColumn)

        Log.d("MediaStore", "$id : $name")
    }
}
```

Access to media created by other applications may require the relevant media permissions, depending on Android version, target SDK, and the type of media being accessed.

# 🗁 Android Media Permissions

Modern Android uses granular media permissions for accessing media created by other applications.

Relevant permissions include:

* `READ_MEDIA_IMAGES`
* `READ_MEDIA_VIDEO`
* `READ_MEDIA_AUDIO`

Android 14 and later also support selected-photo and selected-video access through `READ_MEDIA_VISUAL_USER_SELECTED`.

For applications targeting modern Android versions, the system photo picker is often preferable when the user only needs to select specific images or videos.

Do not request permissions for media categories the application does not need.

# 🗁 Android Photo Picker

The Android Photo Picker provides a system interface for selecting photos and videos.

It allows users to select media without granting broad access to their entire media library.

Example:

```kotlin
private val photoPickerLauncher =
    registerForActivityResult(
        ActivityResultContracts.PickVisualMedia()
    ) { uri ->

        uri?.let {
            // Process the selected media URI.
        }
    }
```

Launch:

```kotlin
photoPickerLauncher.launch(
    PickVisualMediaRequest(
        ActivityResultContracts.PickVisualMedia.ImageAndVideo
    )
)
```

For multiple selection:

```kotlin
private val multiplePhotoPickerLauncher =
    registerForActivityResult(
        ActivityResultContracts.PickMultipleVisualMedia()
    ) { uris ->

        uris.forEach { uri ->
            // Process each selected media URI.
        }
    }
```

The system may provide a compatible fallback on supported devices.

# 🗁 SharedPreferences

SharedPreferences is a legacy Android key-value storage API.

It is commonly used for small application preferences.

Example:

```kotlin
val preferences = getSharedPreferences(
    "app_settings",
    MODE_PRIVATE
)

preferences.edit()
    .putString("username", "Muhammad")
    .putBoolean("dark_mode", true)
    .apply()
```

Read values:

```kotlin
val username = preferences.getString("username", "")
val darkMode = preferences.getBoolean("dark_mode", false)
```

Remove a value:

```kotlin
preferences.edit()
    .remove("username")
    .apply()
```

Clear all values:

```kotlin
preferences.edit()
    .clear()
    .apply()
```

`apply()` updates the in-memory preference state immediately and writes changes asynchronously.

`commit()` performs a synchronous write and returns a Boolean result. Avoid using it on the main thread.

# 🗁 SharedPreferences Limitations

SharedPreferences has several limitations:

* It stores key-value data rather than relational records.
* It does not provide a Flow-based reactive API.
* It has limited type support.
* It does not provide built-in database transactions across multiple records.
* Concurrent access and complex data management require careful handling.

For modern application preference storage, AndroidX DataStore is generally preferred.

# 🗁 DataStore

DataStore is a modern AndroidX storage solution for small amounts of application data.

It provides asynchronous data access using Kotlin coroutines and Flow.

Two primary variants are available:

| Variant | Purpose |
|---|---|
| Preferences DataStore | Key-value preference storage |
| Proto DataStore | Strongly typed structured data |

DataStore provides a safer and more modern alternative to SharedPreferences for many preference-storage use cases.

# 🗁 Preferences DataStore Dependencies

Add the dependency:

```kotlin
dependencies {
    implementation("androidx.datastore:datastore-preferences:<version>")
}
```

Use a compatible stable version.

# 🗁 Creating Preferences DataStore

Define a DataStore instance:

```kotlin
val Context.dataStore by preferencesDataStore(
    name = "settings"
)
```

Required imports:

```kotlin
import android.content.Context
import androidx.datastore.preferences.preferencesDataStore
```

The delegate should be declared once at the appropriate top-level scope rather than creating multiple DataStore instances for the same file.

# 🗁 Writing Preferences

Define a preference key:

```kotlin
val DARK_MODE = booleanPreferencesKey("dark_mode")
```

Write a value:

```kotlin
suspend fun saveDarkMode(
    context: Context,
    enabled: Boolean
) {
    context.dataStore.edit { preferences ->
        preferences[DARK_MODE] = enabled
    }
}
```

The operation is suspending and should be called from a suitable coroutine.

# 🗁 Reading Preferences

Read values using the DataStore Flow:

```kotlin
val darkModeFlow: Flow<Boolean> =
    context.dataStore.data.map { preferences ->
        preferences[DARK_MODE] ?: false
    }
```

Collect the Flow from an appropriate lifecycle-aware coroutine scope.

# 🗁 Preferences DataStore Example

A simple repository:

```kotlin
class SettingsRepository(
    private val context: Context
) {

    private val DARK_MODE =
        booleanPreferencesKey("dark_mode")

    val darkMode: Flow<Boolean> =
        context.dataStore.data.map { preferences ->
            preferences[DARK_MODE] ?: false
        }

    suspend fun setDarkMode(enabled: Boolean) {
        context.dataStore.edit { preferences ->
            preferences[DARK_MODE] = enabled
        }
    }
}
```

In production code, define reusable keys and DataStore instances consistently.

# 🗁 Proto DataStore

Proto DataStore stores strongly typed structured data using Protocol Buffers.

It is suitable when the application needs a defined data model rather than a collection of independent preferences.

A typical setup involves:

* Defining a `.proto` schema.
* Configuring the Protocol Buffers Gradle plugin.
* Generating Kotlin or Java message classes.
* Creating a DataStore serializer.
* Reading and updating typed records.

Proto DataStore provides schema-based storage and type safety.

# 🗁 Room Database

Room is an AndroidX persistence library built on top of SQLite.

It provides an abstraction layer for relational database operations.

Room offers:

* Entity definitions.
* Data Access Objects (DAOs).
* Database management.
* SQL query validation at compile time.
* Flow and coroutine support.
* Migration support.
* Transaction management.

Room is recommended for structured local application data.

# 🗁 Room Architecture

```mermaid id="q66m0m"
flowchart TD
    A["UI Layer"] --> B["ViewModel"]
    B --> C["Repository"]
    C --> D["Room Database"]
    D --> E["DAO"]
    E --> F["SQLite"]
    F --> G["Database File"]
```

A repository provides a clean boundary between UI logic and persistence operations.

# 🗁 Room Dependencies

Add Room dependencies:

```kotlin
dependencies {
    implementation("androidx.room:room-runtime:<version>")
    implementation("androidx.room:room-ktx:<version>")
    ksp("androidx.room:room-compiler:<version>")
}
```

Configure KSP in the Gradle project using a version compatible with the Kotlin plugin.

Room artifacts should use matching compatible versions.

# 🗁 Room Entity

An Entity represents a database table.

Example:

```kotlin
@Entity(tableName = "users")
data class User(

    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,

    val name: String,

    val email: String
)
```

The Entity defines the table structure.

# 🗁 Room DAO

DAO stands for Data Access Object.

It defines database operations.

Example:

```kotlin
@Dao
interface UserDao {

    @Insert
    suspend fun insert(user: User)

    @Update
    suspend fun update(user: User)

    @Delete
    suspend fun delete(user: User)

    @Query("SELECT * FROM users")
    fun getAllUsers(): Flow<List<User>>

    @Query("SELECT * FROM users WHERE id = :userId")
    suspend fun getUserById(userId: Int): User?
}
```

A DAO keeps database access operations separate from UI logic.

# 🗁 Room Database Class

Create the database class:

```kotlin
@Database(
    entities = [User::class],
    version = 1,
    exportSchema = true
)
abstract class AppDatabase : RoomDatabase() {

    abstract fun userDao(): UserDao
}
```

The database class defines the database configuration and exposes DAOs.

# 🗁 Creating a Room Database Instance

Create the database instance:

```kotlin
val database = Room.databaseBuilder(
    applicationContext,
    AppDatabase::class.java,
    "app_database"
).build()
```

In a real application, manage the database instance through dependency injection or an application-level database provider.

Avoid creating a new database instance for every query.

# 🗁 Room CRUD Operations

CRUD represents four basic database operations:

* Create.
* Read.
* Update.
* Delete.

Insert:

```kotlin
userDao.insert(
    User(
        name = "Muhammad",
        email = "user@example.com"
    )
)
```

Read:

```kotlin
userDao.getAllUsers()
```

Update:

```kotlin
userDao.update(
    User(
        id = 1,
        name = "Updated User",
        email = "updated@example.com"
    )
)
```

Delete:

```kotlin
userDao.delete(user)
```

Database operations should be performed asynchronously rather than blocking the main thread.

# 🗁 Room Relationships

Room supports relationships between database entities.

Common relationship types include:

* One-to-one.
* One-to-many.
* Many-to-many.

For example, one user can have multiple orders.

```mermaid id="8hxk47"
erDiagram
    USER ||--o{ ORDER : places
    USER {
        int id PK
        string name
    }
    ORDER {
        int id PK
        int userId FK
        double total
    }
```

Room can represent these relationships using foreign keys and relation data classes.

# 🗁 Room Migrations

A database migration changes the database schema while preserving existing data.

For example, adding a column to an existing table requires a schema migration.

Example:

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {

    override fun migrate(db: SupportSQLiteDatabase) {

        db.execSQL(
            "ALTER TABLE users ADD COLUMN phone TEXT"
        )
    }
}
```

Register the migration:

```kotlin
Room.databaseBuilder(
    context,
    AppDatabase::class.java,
    "app_database"
)
    .addMigrations(MIGRATION_1_2)
    .build()
```

Test migrations carefully.

Avoid destructive migrations for applications that must preserve user data.

# 🗁 SQLite

SQLite is a lightweight relational database engine.

Android includes SQLite support.

Room is built on top of SQLite and provides a higher-level programming interface.

Example SQL:

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT UNIQUE
);
```

Insert:

```sql
INSERT INTO users (name, email)
VALUES ('Muhammad', 'user@example.com');
```

Read:

```sql
SELECT * FROM users;
```

Update:

```sql
UPDATE users
SET name = 'Updated User'
WHERE id = 1;
```

Delete:

```sql
DELETE FROM users
WHERE id = 1;
```

For most modern Android applications, Room is preferable to directly managing SQLiteOpenHelper and raw SQL APIs.

# 🗁 Storage Security

Application data can contain sensitive information.

Examples include:

* User identity information.
* Authentication tokens.
* Private documents.
* Personal records.
* Financial information.

Storage security should be considered during application architecture design.

Important practices:

* Avoid storing passwords in plain text.
* Avoid logging sensitive values.
* Restrict file access.
* Validate external input.
* Use Android Keystore for cryptographic key management.
* Encrypt sensitive data when the threat model requires it.
* Use secure network communication for remote data.
* Do not store secrets directly in source code.

# 🗁 Android Keystore

Android Keystore allows applications to create and manage cryptographic keys.

Keys can be configured so that key material is protected by the platform and, on supported devices, hardware-backed security.

Typical uses include:

* Encrypting sensitive application data.
* Signing data.
* Protecting encryption keys.
* Supporting authentication-related cryptographic operations.

Android Keystore is not a general-purpose database or a place to store passwords.

# 🗁 Encrypted Storage

For sensitive information, encryption can be used together with suitable storage mechanisms.

A common architecture is:

```mermaid id="4rj29a"
flowchart TD
    A["Application Data"] --> B["Encryption Layer"]
    C["Android Keystore"] --> B
    B --> D["Encrypted File or Database"]
    D --> E["Protected Application Storage"]
```

Use well-reviewed cryptographic libraries and platform APIs.

Do not design custom encryption algorithms.

The encryption approach should account for key storage, backup behavior, key invalidation, and recovery requirements.

# 🗁 Android Backup and Restore

Android supports backup and restore mechanisms for application data.

Backup behavior depends on:

* Android version.
* Application target SDK.
* Manifest configuration.
* Backup rules.
* Device backup settings.
* Data type and storage location.

Sensitive data should be excluded from backup when required by the application's security model.

Applications can configure backup behavior using supported data extraction and backup rules.

Do not assume that every file, database, or preference is automatically backed up.

# 🗁 Storage and Application Uninstallation

Application uninstallation normally removes application-specific data.

This includes:

* Internal application files.
* App-specific external files.
* Application databases.
* Application preferences.
* Application cache.

Shared media and documents saved through shared storage or user-selected locations may remain after uninstalling the application.

Do not use shared storage as an undocumented way to preserve application data after uninstallation.

# 🗁 Storage Performance Best Practices

* Perform expensive file operations away from the main thread.
* Use Room for structured relational data.
* Use DataStore for small preference data.
* Avoid repeatedly opening database instances.
* Use database indexes for frequently queried columns.
* Use pagination for large datasets.
* Avoid reading large files completely into memory.
* Use streaming for large file transfers.
* Clean up unnecessary cache files.
* Avoid excessive database writes.
* Use transactions for related database operations.
* Measure performance before optimizing.

# 🗁 Common Storage Mistakes

**Mistake: Using SharedPreferences for Complex Data**

SharedPreferences is not designed for relational or complex structured records.

Better approach:

* Use DataStore for application preferences.
* Use Room for structured records.

**Mistake: Storing Important Data in Cache**

Android may remove cache files.

Better approach:

* Use persistent application storage for important files.
* Regenerate temporary cache data when necessary.

**Mistake: Assuming External Storage Is Always Available**

External storage can be unavailable or inaccessible.

Better approach:

* Check the returned directory.
* Handle file operation failures.
* Provide appropriate fallback behavior.

**Mistake: Performing Database Queries on the Main Thread**

Long-running queries can freeze the user interface.

Better approach:

* Use suspend DAO methods.
* Use Flow for observable queries.
* Perform database operations using appropriate coroutine dispatching.

**Mistake: Requesting Broad Storage Permissions Unnecessarily**

Modern Android provides specialized APIs for common storage tasks.

Better approach:

* Use the Photo Picker for user-selected media.
* Use MediaStore for shared media.
* Use SAF for user-selected documents.

**Mistake: Ignoring Database Migrations**

Changing an Entity without updating the database schema can break existing installations.

Better approach:

* Increment the database version.
* Define migrations.
* Test upgrades using existing database files.

# 🗁 Practical Exercises

**Exercise 1: Internal File Storage**

* Create a text file in internal storage.
* Write user notes into it.
* Read the file.
* Update the content.
* Delete the file.

**Exercise 2: Cache Management**

* Download or generate a temporary image.
* Save it in the cache directory.
* Display it.
* Implement cleanup for unnecessary cache files.

**Exercise 3: Preferences DataStore**

* Create a settings repository.
* Store a dark-mode preference.
* Read the preference using Flow.
* Update the setting from a UI control.
* Restore the setting after restarting the application.

**Exercise 4: Room Database**

* Create a User Entity.
* Implement a UserDao.
* Create an AppDatabase.
* Insert and retrieve records.
* Implement update and delete operations.

**Exercise 5: Room Relationships**

* Create User and Order entities.
* Define a one-to-many relationship.
* Query users with their associated orders.
* Display the results.

**Exercise 6: Database Migration**

* Create a database with one table.
* Add a new column.
* Increase the database version.
* Implement a migration.
* Verify that existing records remain available.

**Exercise 7: Storage Access Framework**

* Open a document using the system picker.
* Read the selected file.
* Create a new document.
* Write generated content to it.

**Exercise 8: MediaStore**

* Save an image to the shared Pictures collection.
* Query the saved image.
* Display the image using its content URI.

**Exercise 9: Storage Security**

* Identify sensitive information in an application.
* Decide which data should be stored locally.
* Evaluate whether encryption is necessary.
* Review backup and logging behavior.
* Document the storage security design.

# 🗁 Useful ADB Commands

List installed packages:

```bash
adb shell pm list packages
```

Inspect application package information:

```bash
adb shell dumpsys package com.example.myapp
```

Inspect application storage usage:

```bash
adb shell dumpsys diskstats
```

Open an application shell where debugging and device permissions allow it:

```bash
adb shell
```

Inspect accessible shared storage:

```bash
ls /sdcard/
```

Access to private application directories is restricted on production devices. Debuggable applications and emulator environments provide additional inspection options.

# 🗁 Official Documentation

* [Data and File Storage Overview](https://developer.android.com/training/data-storage)
* [App-Specific Storage](https://developer.android.com/training/data-storage/app-specific)
* [Shared Storage](https://developer.android.com/training/data-storage/shared)
* [Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider)
* [MediaStore](https://developer.android.com/reference/android/provider/MediaStore)
* [Android Photo Picker](https://developer.android.com/training/data-storage/shared/photopicker)
* [Preferences DataStore](https://developer.android.com/topic/libraries/architecture/datastore)
* [Room Persistence Library](https://developer.android.com/training/data-storage/room)
* [SQLite](https://developer.android.com/training/data-storage/sqlite)
* [Android Keystore](https://developer.android.com/privacy-and-security/keystore)
* [Android Backup](https://developer.android.com/identity/data/autobackup)

# 🗁 Final Notes

Android provides multiple storage mechanisms because application data has different structures, lifetimes, privacy requirements, and access patterns.

Use DataStore for small preferences, Room for relational data, internal storage for private files, MediaStore for shared media, and the Storage Access Framework for user-selected documents.

Choose storage based on the data's purpose rather than convenience alone.

The next topic is Android Networking, which covers HTTP communication, REST APIs, Retrofit, OkHttp, coroutines, JSON serialization, and network security.
