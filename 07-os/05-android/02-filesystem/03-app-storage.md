# Android Application Storage

Android application storage refers to the mechanisms an application uses to save, retrieve, organize, and delete its data.

Android provides several storage options with different privacy, accessibility, persistence, and lifecycle characteristics.

Choosing the correct storage mechanism is important for application security, performance, maintainability, and user experience.

# 🗁 Application Storage Architecture

Android applications commonly use the following storage mechanisms:

* Internal files storage.
* Internal cache storage.
* SharedPreferences.
* DataStore.
* SQLite databases.
* Room databases.
* App-specific external storage.
* Shared storage through MediaStore and the Storage Access Framework.

### 🖆 Storage architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Application Storage]
    B --> C[Internal Files]
    B --> D[Preferences]
    B --> E[Database]
    B --> F[Cache]
    B --> G[External Storage]
    C --> H[Private Application Data]
    D --> H
    E --> H
    F --> H
    G --> I[App-Specific or Shared Content]
```

### 🖆 Choosing a storage mechanism

| Storage mechanism | Suitable data |
|---|---|
| Internal files | Documents and application-generated files |
| SharedPreferences | Small key-value settings in legacy applications |
| DataStore | Modern asynchronous key-value or typed preferences |
| SQLite | Structured relational data |
| Room | Structured relational data with an abstraction over SQLite |
| Cache | Temporary and recreatable data |
| App-specific external storage | Larger application-owned files |
| MediaStore | Shared images, videos, and audio |
| Storage Access Framework | User-selected documents and directories |

# 🗁 Internal Application Files

Internal files storage is designed for files that belong exclusively to an application.

Android creates a private application directory and provides APIs to manage files within it.

### 🖆 Internal storage directory

The internal files directory is accessible through `filesDir`.

```kotlin
val directory = filesDir

println(directory.absolutePath)
```

A typical directory structure looks like this:

```text
/data/user/0/com.example.app/
├── cache/
├── code_cache/
├── databases/
├── files/
│   ├── documents/
│   ├── exports/
│   └── settings.json
├── no_backup/
└── shared_prefs/
```

### 🖆 Creating a directory

```kotlin
val documentsDirectory = File(filesDir, "documents")

if (!documentsDirectory.exists()) {
    documentsDirectory.mkdirs()
}
```

### 🖆 Writing a file

```kotlin
val file = File(filesDir, "notes.txt")

file.writeText("Learning Android application storage")
```

### 🖆 Reading a file

```kotlin
val file = File(filesDir, "notes.txt")

if (file.exists()) {
    val content = file.readText()
    println(content)
}
```

### 🖆 Appending content

```kotlin
val file = File(filesDir, "notes.txt")

file.appendText("\nAdditional information")
```

### 🖆 Deleting a file

```kotlin
val file = File(filesDir, "notes.txt")

if (file.exists()) {
    file.delete()
}
```

### 🖆 Listing files

```kotlin
filesDir.listFiles()?.forEach { file ->
    println(file.name)
}
```

# 🗁 Application Cache

Application cache stores temporary data that can be recreated when necessary.

Android provides an internal cache directory through `cacheDir`.

### 🖆 Creating a cache file

```kotlin
val cacheFile = File(cacheDir, "response.json")

cacheFile.writeText("""{"status":"success"}""")
```

### 🖆 Reading cache data

```kotlin
val cacheFile = File(cacheDir, "response.json")

if (cacheFile.exists()) {
    val response = cacheFile.readText()
    println(response)
}
```

### 🖆 Clearing application cache

```kotlin
cacheDir.listFiles()?.forEach { file ->
    file.deleteRecursively()
}
```

### 🖆 Cache storage guidelines

* Store temporary information only.
* Do not rely on cache files for permanent data.
* Remove obsolete files when appropriate.
* Avoid unnecessary duplication of large resources.
* Handle missing cache files gracefully.

# 🗁 SharedPreferences

SharedPreferences is a legacy Android API for storing small amounts of key-value data.

It is commonly used for simple application settings and preferences.

### 🖆 Common use cases

* Theme selection.
* Notification preferences.
* Display configuration.
* Small application settings.
* Simple feature flags.

For new applications, Android DataStore is generally preferred for asynchronous and more robust preference storage.

### 🖆 Creating SharedPreferences

```kotlin
val preferences = getSharedPreferences(
    "app_settings",
    MODE_PRIVATE
)
```

### 🖆 Writing values

```kotlin
preferences.edit()
    .putString("username", "developer")
    .putBoolean("notifications_enabled", true)
    .putInt("font_size", 16)
    .apply()
```

### 🖆 Reading values

```kotlin
val username = preferences.getString(
    "username",
    "Guest"
)

val notificationsEnabled = preferences.getBoolean(
    "notifications_enabled",
    true
)

val fontSize = preferences.getInt(
    "font_size",
    14
)
```

### 🖆 Removing a value

```kotlin
preferences.edit()
    .remove("username")
    .apply()
```

### 🖆 Clearing preferences

```kotlin
preferences.edit()
    .clear()
    .apply()
```

### 🖆 apply() and commit()

| Method | Behavior |
|---|---|
| `apply()` | Updates in-memory preferences immediately and writes asynchronously |
| `commit()` | Writes synchronously and returns a success result |

`apply()` is generally preferred for ordinary application preference updates because it avoids blocking the calling thread.

# 🗁 Android DataStore

DataStore is a modern Android data storage solution designed to replace many SharedPreferences use cases.

It provides asynchronous data operations using Kotlin coroutines and Flow.

Two major DataStore approaches are available:

* Preferences DataStore.
* Proto DataStore.

### 🖆 Preferences DataStore

Preferences DataStore stores key-value data without requiring a predefined schema.

Typical use cases include:

* Theme preferences.
* Application settings.
* Feature configuration.
* Small user preferences.

### 🖆 Adding the dependency

```kotlin
dependencies {
    implementation(
        "androidx.datastore:datastore-preferences:<version>"
    )
}
```

Use the current stable version provided by the AndroidX release documentation.

### 🖆 Defining a DataStore instance

```kotlin
val Context.dataStore by preferencesDataStore(
    name = "app_settings"
)
```

### 🖆 Writing preferences

```kotlin
val THEME_KEY = stringPreferencesKey("theme")

suspend fun saveTheme(context: Context, theme: String) {
    context.dataStore.edit { preferences ->
        preferences[THEME_KEY] = theme
    }
}
```

### 🖆 Reading preferences

```kotlin
val themeFlow: Flow<String> =
    context.dataStore.data.map { preferences ->
        preferences[THEME_KEY] ?: "system"
    }
```

### 🖆 DataStore characteristics

* Asynchronous data access.
* Kotlin Flow integration.
* Transactional updates.
* Suitable for small application settings.
* Preferences DataStore does not require a predefined schema.
* Proto DataStore uses a defined serialization schema.

# 🗁 SQLite Database

SQLite is a lightweight relational database engine commonly used in Android applications.

It stores structured information in database files and supports SQL queries.

### 🖆 Common use cases

* Offline application data.
* User records.
* Transaction history.
* Product catalogs.
* Structured application information.
* Relational data.

### 🖆 SQLite database architecture

```mermaid
flowchart TD
    A[Android Application] --> B[SQLite API]
    B --> C[SQLite Database Engine]
    C --> D[Database File]
    D --> E[Tables]
    E --> F[Rows and Columns]
```

### 🖆 Creating a database

Android provides `SQLiteOpenHelper` for managing database creation and version upgrades.

```kotlin
class AppDatabase(context: Context) :
    SQLiteOpenHelper(context, "app.db", null, 1) {

    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(
            """
            CREATE TABLE users (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                email TEXT NOT NULL
            )
            """.trimIndent()
        )
    }

    override fun onUpgrade(
        db: SQLiteDatabase,
        oldVersion: Int,
        newVersion: Int
    ) {
        // Implement schema migration logic.
    }
}
```

### 🖆 Inserting records

```kotlin
val values = ContentValues().apply {
    put("name", "Muhammad")
    put("email", "user@example.com")
}

val id = database.writableDatabase.insert(
    "users",
    null,
    values
)
```

### 🖆 Querying records

```kotlin
val cursor = database.readableDatabase.query(
    "users",
    arrayOf("id", "name", "email"),
    null,
    null,
    null,
    null,
    "name ASC"
)

cursor.use {
    while (it.moveToNext()) {
        val name = it.getString(
            it.getColumnIndexOrThrow("name")
        )

        println(name)
    }
}
```

### 🖆 Updating records

```kotlin
val values = ContentValues().apply {
    put("name", "Updated Name")
}

database.writableDatabase.update(
    "users",
    values,
    "id = ?",
    arrayOf("1")
)
```

### 🖆 Deleting records

```kotlin
database.writableDatabase.delete(
    "users",
    "id = ?",
    arrayOf("1")
)
```

# 🗁 Room Database

Room is an Android persistence library that provides an abstraction layer over SQLite.

It simplifies database access through:

* Entities.
* Data Access Objects (DAOs).
* Database classes.
* Compile-time SQL query validation.
* Database migration support.
* Kotlin coroutine and Flow integration.

### 🖆 Room architecture

```mermaid
flowchart TD
    A[Android Application] --> B[Repository]
    B --> C[DAO]
    C --> D[Room Database]
    D --> E[SQLite]
    E --> F[Database File]
```

### 🖆 Adding Room dependencies

```kotlin
dependencies {
    implementation("androidx.room:room-runtime:<version>")
    implementation("androidx.room:room-ktx:<version>")
    ksp("androidx.room:room-compiler:<version>")
}
```

The compiler dependency and plugin configuration should match the Room version and selected build setup.

### 🖆 Defining an entity

```kotlin
@Entity(tableName = "users")
data class User(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,

    val name: String,

    val email: String
)
```

### 🖆 Defining a DAO

```kotlin
@Dao
interface UserDao {

    @Insert
    suspend fun insert(user: User)

    @Query("SELECT * FROM users")
    fun getAll(): Flow<List<User>>

    @Query("SELECT * FROM users WHERE id = :id")
    suspend fun getById(id: Int): User?

    @Delete
    suspend fun delete(user: User)
}
```

### 🖆 Defining the database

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

### 🖆 Creating a database instance

```kotlin
val database = Room.databaseBuilder(
    applicationContext,
    AppDatabase::class.java,
    "app_database"
).build()
```

### 🖆 Using the DAO

```kotlin
val user = User(
    name = "Developer",
    email = "developer@example.com"
)

database.userDao().insert(user)
```

Database operations should be executed using appropriate coroutine scopes and should not block the main thread.

# 🗁 Database Migration

Database migration is the process of changing a database schema while preserving existing data.

Examples include:

* Adding a new table.
* Adding a column.
* Changing indexes.
* Updating constraints.
* Transforming stored information.

### 🖆 Migration concept

```mermaid
flowchart TD
    A[Existing Database Version] --> B[Migration Logic]
    B --> C[Schema Changes]
    C --> D[New Database Version]
    D --> E[Existing Data Preserved]
```

### 🖆 Example Room migration

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {

    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL(
            "ALTER TABLE users ADD COLUMN age INTEGER NOT NULL DEFAULT 0"
        )
    }
}
```

Register the migration when creating the database:

```kotlin
val database = Room.databaseBuilder(
    applicationContext,
    AppDatabase::class.java,
    "app_database"
)
    .addMigrations(MIGRATION_1_2)
    .build()
```

For production applications, migrations should be tested against real database states. Destructive migrations should not be used when existing user data must be preserved.

# 🗁 Application Storage Security

Application storage may contain sensitive information.

Examples include:

* User credentials.
* Authentication tokens.
* Personal documents.
* Financial information.
* Private application databases.
* User-generated content.

### 🖆 Storage security principles

* Keep private information in internal application storage.
* Avoid storing credentials as plain text.
* Use Android Keystore for cryptographic key management.
* Encrypt sensitive information when required.
* Restrict exported application components.
* Validate files received from external sources.
* Avoid logging confidential storage content.
* Use appropriate backup rules.

### 🖆 Android Keystore

Android Keystore provides a secure facility for generating and managing cryptographic keys.

Keys can be configured so that sensitive key material is not directly exposed to the application process.

A typical security workflow is:

```mermaid
flowchart TD
    A[Application Needs Encryption] --> B[Request Key from Android Keystore]
    B --> C[Cryptographic Operation]
    C --> D[Encrypted Application Data]
    D --> E[Private Application Storage]
    E --> F[Retrieve Encrypted Data]
    F --> G[Decrypt Using Keystore Key]
```

Keystore protects key material and provides cryptographic operations; it does not automatically encrypt every application file.

# 🗁 Backup and Restore

Android provides backup mechanisms for supported application data.

Applications should distinguish between:

* Data that should be backed up.
* Data that should be excluded.
* Temporary data that can be recreated.
* Sensitive information that should not be transferred.

### 🖆 Backup considerations

* Define backup rules.
* Exclude temporary cache files.
* Avoid backing up data that should remain device-specific.
* Consider encryption requirements.
* Test restore behavior.
* Handle restored database versions safely.

The `no_backup` directory is intended for files that should not be included in standard application backup mechanisms.

# 🗁 ADB Application Storage Inspection

ADB can help inspect application package information and storage behavior.

### 🖆 List installed packages

```bash
adb shell pm list packages
```

### 🖆 Inspect application package details

```bash
adb shell dumpsys package com.example.app
```

### 🖆 Inspect application disk usage

```bash
adb shell dumpsys diskstats
```

### 🖆 Access a debuggable application's private directory

```bash
adb shell run-as com.example.app pwd
```

### 🖆 List application files

```bash
adb shell run-as com.example.app ls -la files
```

### 🖆 Inspect application databases

For a debuggable application:

```bash
adb shell run-as com.example.app ls -la databases
```

Access depends on the application's debuggable configuration and the device's security policies.

# 🗁 Practical Exercises

### 🖆 Exercise: Implement internal file storage

1. Create a basic Android application.
2. Add a text input.
3. Save its contents into internal storage.
4. Read the saved file.
5. Display the contents.
6. Add a delete operation.

### 🖆 Exercise: Implement application preferences

1. Create a settings screen.
2. Add a theme selection option.
3. Store the selected theme using Preferences DataStore.
4. Observe the selected value using Flow.
5. Restore the setting after restarting the application.

### 🖆 Exercise: Build a Room database

1. Create a `User` entity.
2. Define a `UserDao`.
3. Create an `AppDatabase`.
4. Insert several records.
5. Query and display the records.
6. Update and delete records.
7. Implement a schema migration.

### 🖆 Exercise: Inspect private application storage

1. Install a debuggable application.
2. Create an internal file.
3. Create an application cache file.
4. Open an ADB shell.
5. Use `run-as` to inspect the application directory.
6. Compare the `files`, `cache`, and `databases` directories.

### 🖆 Exercise: Test application data lifecycle

1. Create internal application data.
2. Create app-specific external data.
3. Create a shared media file using MediaStore.
4. Uninstall the application.
5. Reinstall the application.
6. Compare which files remain available.

# 🗁 Key Takeaways

* Android applications have several storage mechanisms for different data requirements.
* Internal files provide private application storage.
* Cache directories hold temporary and recreatable information.
* SharedPreferences is a legacy key-value storage API.
* DataStore provides modern asynchronous preference storage.
* SQLite provides relational database functionality.
* Room simplifies SQLite database operations.
* Database migrations preserve existing information during schema changes.
* Android Keystore supports secure cryptographic key management.
* Backup rules control which application files are eligible for backup.
* ADB and `run-as` help inspect application storage during development.

# 🗁 Knowledge Check

1. What is the purpose of internal application storage?
2. What is the difference between `filesDir` and `cacheDir`?
3. What kind of information is appropriate for SharedPreferences?
4. Why is DataStore preferred for many new preference-storage use cases?
5. What is the relationship between SQLite and Room?
6. What are Room entities and DAOs?
7. What is database migration?
8. Why should database operations avoid blocking the main thread?
9. What is the purpose of Android Keystore?
10. What is the purpose of the `no_backup` directory?
11. How can ADB access the private files of a debuggable application?
12. What happens to application-private data when an application is uninstalled?

**You are ready to move on when:** you can implement file storage, preferences, and database persistence; select appropriate storage mechanisms; manage database migrations; and inspect application data using ADB.
