# Android Content Providers

A Content Provider is an Android application component that manages and exposes structured application data to other application components.

It provides a standardized interface for accessing and modifying data through content URIs.

Content Providers are commonly used when applications need to share data securely with other applications.

Examples include:

* Contacts.
* Calendar events.
* Media files.
* Documents.
* Application-managed databases.
* Shared structured records.

A Content Provider abstracts the underlying storage implementation and provides a consistent interface for data operations.

# 🗁 Understanding Content Providers

A Content Provider acts as an abstraction layer between application data and components that access it.

Applications interact with providers through the `ContentResolver` API rather than directly accessing the provider's internal database.

### 🖆 Content Provider architecture

```mermaid
flowchart TD
    A[Client Application] --> B[ContentResolver]
    B --> C[Android Framework]
    C --> D[Content Provider]
    D --> E[Data Access Logic]
    E --> F[SQLite Database or Other Storage]
    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

### 🖆 Content Provider responsibilities

* Manage structured application data.
* Expose data through content URIs.
* Support querying and modifying data.
* Enforce access permissions.
* Abstract the underlying storage system.
* Notify observers when data changes.

# 🗁 Content Provider Architecture

Content Providers are based on several Android framework classes.

| Component | Responsibility |
|---|---|
| `ContentProvider` | Defines the provider implementation |
| `ContentResolver` | Client-side interface for accessing providers |
| `Uri` | Identifies a particular data resource |
| `Cursor` | Represents query results |
| `ContentValues` | Holds values for insert and update operations |
| `UriMatcher` | Matches incoming URIs against configured patterns |
| `ContentObserver` | Observes changes to content data |

### 🖆 Communication flow

```mermaid
sequenceDiagram
    participant App as Client Application
    participant CR as ContentResolver
    participant CP as ContentProvider
    participant DB as Data Storage

    App->>CR: Query Content URI
    CR->>CP: query()
    CP->>DB: Execute Query
    DB-->>CP: Return Records
    CP-->>CR: Return Cursor
    CR-->>App: Deliver Results
```

# 🗁 Content URIs

A Content URI identifies a resource exposed by a Content Provider.

A typical Content URI follows this structure:

```text
content://authority/path/id
```

### 🖆 URI components

| Component | Description |
|---|---|
| `content://` | URI scheme used by Android content providers |
| `authority` | Uniquely identifies the provider |
| `path` | Identifies a collection or resource |
| `id` | Optional identifier for an individual record |

### 🖆 Example

```text
content://com.example.app.provider/users
```

This URI identifies the users collection exposed by the provider.

An individual record might be identified as:

```text
content://com.example.app.provider/users/101
```

### 🖆 Content URI structure

```mermaid
flowchart TD
    A[content://com.example.app.provider/users/101]
    A --> B[content://]
    A --> C[com.example.app.provider]
    A --> D[users]
    A --> E[101]
    B --> F[URI Scheme]
    C --> G[Authority]
    D --> H[Collection Path]
    E --> I[Record ID]
```

# 🗁 Creating a Content Provider

A custom Content Provider is implemented by extending the Android `ContentProvider` class.

The provider must implement the required data-access methods.

### 🖆 Main provider methods

| Method | Purpose |
|---|---|
| `onCreate()` | Initializes the provider |
| `query()` | Retrieves records |
| `insert()` | Inserts a record |
| `update()` | Updates existing records |
| `delete()` | Deletes records |
| `getType()` | Returns the MIME type for a URI |

### 🖆 Basic Content Provider structure

```kotlin
class UserProvider : ContentProvider() {

    override fun onCreate(): Boolean {
        return true
    }

    override fun query(
        uri: Uri,
        projection: Array<out String>?,
        selection: String?,
        selectionArgs: Array<out String>?,
        sortOrder: String?
    ): Cursor? {
        return null
    }

    override fun insert(
        uri: Uri,
        values: ContentValues?
    ): Uri? {
        return null
    }

    override fun update(
        uri: Uri,
        values: ContentValues?,
        selection: String?,
        selectionArgs: Array<out String>?
    ): Int {
        return 0
    }

    override fun delete(
        uri: Uri,
        selection: String?,
        selectionArgs: Array<out String>?
    ): Int {
        return 0
    }

    override fun getType(uri: Uri): String? {
        return null
    }
}
```

This is a structural example. A production provider must validate incoming URIs, implement data operations, and enforce appropriate access controls.

# 🗁 Defining a Content Authority

The authority identifies a Content Provider.

It is commonly based on the application's package name with an additional provider-specific suffix.

### 🖆 Example

```kotlin
object UserContract {

    const val AUTHORITY =
        "com.example.app.provider"

    val CONTENT_URI: Uri =
        Uri.parse("content://$AUTHORITY/users")
}
```

The authority must match the manifest declaration.

# 🗁 Using UriMatcher

`UriMatcher` helps determine which collection or individual record is requested.

### 🖆 URI patterns

```kotlin
private val uriMatcher = UriMatcher(
    UriMatcher.NO_MATCH
).apply {

    addURI(
        UserContract.AUTHORITY,
        "users",
        1
    )

    addURI(
        UserContract.AUTHORITY,
        "users/#",
        2
    )
}
```

The patterns represent:

| Pattern | Meaning |
|---|---|
| `users` | Entire users collection |
| `users/#` | A specific user identified by a numeric ID |

### 🖆 Matching a URI

```kotlin
val match = uriMatcher.match(uri)

when (match) {

    1 -> {
        // Handle users collection.
    }

    2 -> {
        // Handle individual user.
    }

    else -> {
        throw IllegalArgumentException(
            "Unknown URI: $uri"
        )
    }
}
```

This allows the provider to apply different query and modification logic based on the requested resource.

# 🗁 Implementing a SQLite Database

A Content Provider commonly uses SQLite as its underlying storage.

Android provides SQLite APIs for managing relational databases.

### 🖆 Database helper

```kotlin
class UserDatabaseHelper(
    context: Context
) : SQLiteOpenHelper(
    context,
    "users.db",
    null,
    1
) {

    override fun onCreate(db: SQLiteDatabase) {

        db.execSQL(
            """
            CREATE TABLE users (
                _id INTEGER PRIMARY KEY AUTOINCREMENT,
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
        // Implement database migration logic.
    }
}
```

### 🖆 Database structure

| Column | Type | Description |
|---|---|---|
| `_id` | INTEGER | Primary key |
| `name` | TEXT | User name |
| `email` | TEXT | User email |

# 🗁 Implementing query()

The `query()` method retrieves records from the provider's data source.

It returns a `Cursor` containing the matching records.

### 🖆 Example

```kotlin
override fun query(
    uri: Uri,
    projection: Array<out String>?,
    selection: String?,
    selectionArgs: Array<out String>?,
    sortOrder: String?
): Cursor? {

    val database = databaseHelper.readableDatabase

    return when (uriMatcher.match(uri)) {

        1 -> database.query(
            "users",
            projection,
            selection,
            selectionArgs,
            null,
            null,
            sortOrder
        )

        else -> throw IllegalArgumentException(
            "Unknown URI: $uri"
        )
    }
}
```

### 🖆 Query parameters

| Parameter | Description |
|---|---|
| `uri` | Identifies the requested resource |
| `projection` | Columns to retrieve |
| `selection` | SQL-style filtering condition |
| `selectionArgs` | Values for selection placeholders |
| `sortOrder` | Result ordering |

Use selection arguments instead of concatenating untrusted values into SQL expressions.

# 🗁 Implementing insert()

The `insert()` method adds a new record to the provider's data source.

### 🖆 Example

```kotlin
override fun insert(
    uri: Uri,
    values: ContentValues?
): Uri {

    require(uriMatcher.match(uri) == 1) {
        "Invalid URI: $uri"
    }

    val database = databaseHelper.writableDatabase

    val id = database.insertOrThrow(
        "users",
        null,
        values ?: ContentValues()
    )

    val newUri = ContentUris.withAppendedId(
        UserContract.CONTENT_URI,
        id
    )

    context?.contentResolver?.notifyChange(
        newUri,
        null
    )

    return newUri
}
```

The returned URI identifies the newly inserted record.

# 🗁 Implementing update()

The `update()` method modifies existing records.

### 🖆 Example

```kotlin
override fun update(
    uri: Uri,
    values: ContentValues?,
    selection: String?,
    selectionArgs: Array<out String>?
): Int {

    require(uriMatcher.match(uri) == 1) {
        "Invalid URI: $uri"
    }

    val database = databaseHelper.writableDatabase

    val count = database.update(
        "users",
        values,
        selection,
        selectionArgs
    )

    if (count > 0) {
        context?.contentResolver?.notifyChange(
            uri,
            null
        )
    }

    return count
}
```

The method returns the number of records updated.

# 🗁 Implementing delete()

The `delete()` method removes records from the provider's data source.

### 🖆 Example

```kotlin
override fun delete(
    uri: Uri,
    selection: String?,
    selectionArgs: Array<out String>?
): Int {

    require(uriMatcher.match(uri) == 1) {
        "Invalid URI: $uri"
    }

    val database = databaseHelper.writableDatabase

    val count = database.delete(
        "users",
        selection,
        selectionArgs
    )

    if (count > 0) {
        context?.contentResolver?.notifyChange(
            uri,
            null
        )
    }

    return count
}
```

The method returns the number of deleted records.

# 🗁 Implementing getType()

The `getType()` method returns the MIME type associated with a Content URI.

Content Providers commonly use two MIME type patterns.

| MIME type pattern | Meaning |
|---|---|
| `vnd.android.cursor.dir/` | Collection of records |
| `vnd.android.cursor.item/` | Individual record |

### 🖆 Example

```kotlin
override fun getType(uri: Uri): String {

    return when (uriMatcher.match(uri)) {

        1 -> "vnd.android.cursor.dir/vnd.example.user"

        2 -> "vnd.android.cursor.item/vnd.example.user"

        else -> throw IllegalArgumentException(
            "Unknown URI: $uri"
        )
    }
}
```

MIME types help applications identify the type of content returned by a provider.

# 🗁 Registering a Content Provider

A Content Provider must be declared in the application's manifest.

### 🖆 AndroidManifest.xml

```xml
<application>

    <provider
        android:name=".UserProvider"
        android:authorities="com.example.app.provider"
        android:enabled="true"
        android:exported="false" />

</application>
```

### 🖆 Important manifest attributes

| Attribute | Description |
|---|---|
| `android:name` | Provider implementation class |
| `android:authorities` | Provider authority |
| `android:enabled` | Enables or disables the provider |
| `android:exported` | Controls access from other applications |
| `android:permission` | Specifies a general access permission |
| `android:readPermission` | Specifies read access permission |
| `android:writePermission` | Specifies write access permission |
| `android:grantUriPermissions` | Allows temporary URI-specific permission grants |

The authority must be unique among installed providers.

# 🗁 Accessing a Content Provider

Applications use `ContentResolver` to communicate with Content Providers.

The ContentResolver provides methods for querying, inserting, updating, and deleting data.

### 🖆 Obtaining ContentResolver

```kotlin
val resolver = contentResolver
```

### 🖆 Querying records

```kotlin
val cursor = contentResolver.query(
    UserContract.CONTENT_URI,
    arrayOf("_id", "name", "email"),
    null,
    null,
    "name ASC"
)

cursor?.use {

    while (it.moveToNext()) {

        val id = it.getLong(
            it.getColumnIndexOrThrow("_id")
        )

        val name = it.getString(
            it.getColumnIndexOrThrow("name")
        )

        Log.d(
            "UserProvider",
            "$id: $name"
        )
    }
}
```

The `use` function closes the Cursor automatically after processing.

# 🗁 Inserting Records Through ContentResolver

Applications can insert records without directly accessing the provider's internal database.

### 🖆 Example

```kotlin
val values = ContentValues().apply {

    put("name", "Muhammad")
    put("email", "user@example.com")
}

val insertedUri = contentResolver.insert(
    UserContract.CONTENT_URI,
    values
)
```

The operation is handled by the provider's `insert()` implementation.

# 🗁 Updating Records Through ContentResolver

The ContentResolver can update existing records.

### 🖆 Example

```kotlin
val values = ContentValues().apply {

    put("name", "Updated User")
}

val updatedRows = contentResolver.update(
    UserContract.CONTENT_URI,
    values,
    "_id = ?",
    arrayOf("101")
)
```

The selection argument identifies the record to update.

# 🗁 Deleting Records Through ContentResolver

The ContentResolver can delete records from the provider.

### 🖆 Example

```kotlin
val deletedRows = contentResolver.delete(
    UserContract.CONTENT_URI,
    "_id = ?",
    arrayOf("101")
)
```

The returned integer represents the number of deleted records.

# 🗁 Content Observers

A ContentObserver allows an application to monitor changes to data exposed through a Content Provider.

When the provider notifies observers, registered applications or components can react to the change.

### 🖆 ContentObserver architecture

```mermaid
flowchart TD
    A[Data Changes] --> B[Content Provider]
    B --> C[notifyChange]
    C --> D[ContentResolver]
    D --> E[Registered ContentObserver]
    E --> F[onChange]
    F --> G[Refresh Application Data]
```

### 🖆 Creating a ContentObserver

```kotlin
val observer = object : ContentObserver(
    Handler(Looper.getMainLooper())
) {

    override fun onChange(selfChange: Boolean) {
        super.onChange(selfChange)

        Log.d(
            "ContentObserver",
            "Provider data changed"
        )
    }
}
```

### 🖆 Registering the observer

```kotlin
contentResolver.registerContentObserver(
    UserContract.CONTENT_URI,
    true,
    observer
)
```

### 🖆 Unregistering the observer

```kotlin
contentResolver.unregisterContentObserver(
    observer
)
```

Observers should be registered and unregistered according to the lifecycle of the component that needs the updates.

# 🗁 Content Provider Permissions

Content Providers can control who can read and modify their data.

Android supports general provider permissions and URI-specific permission grants.

### 🖆 General read and write permissions

```xml
<permission
    android:name="com.example.app.READ_USERS"
    android:protectionLevel="signature" />

<permission
    android:name="com.example.app.WRITE_USERS"
    android:protectionLevel="signature" />

<provider
    android:name=".UserProvider"
    android:authorities="com.example.app.provider"
    android:exported="true"
    android:readPermission="com.example.app.READ_USERS"
    android:writePermission="com.example.app.WRITE_USERS" />
```

This configuration allows applications holding the appropriate permissions to access the provider.

### 🖆 URI-specific permissions

A provider can grant temporary access to a particular URI.

```xml
<provider
    android:name=".DocumentProvider"
    android:authorities="com.example.app.documents"
    android:exported="true"
    android:grantUriPermissions="true" />
```

A URI permission can be granted through an Intent:

```kotlin
val intent = Intent(Intent.ACTION_SEND).apply {

    type = "application/pdf"

    putExtra(Intent.EXTRA_STREAM, documentUri)

    addFlags(
        Intent.FLAG_GRANT_READ_URI_PERMISSION
    )
}
```

URI permissions allow controlled access without granting unrestricted access to the entire provider.

# 🗁 Android Built-in Content Providers

Android provides several built-in Content Providers for accessing shared system data.

Examples include:

| Provider | Purpose |
|---|---|
| Contacts Provider | Contact information |
| MediaStore | Images, audio, and video |
| Calendar Provider | Calendar events and calendars |
| Documents Provider | Document and file access integration |

Access to these providers depends on Android permissions, user consent, and platform restrictions.

### 🖆 Contacts Provider example

Applications can query contacts using the Contacts Provider.

```kotlin
val projection = arrayOf(
    ContactsContract.Contacts._ID,
    ContactsContract.Contacts.DISPLAY_NAME
)

val cursor = contentResolver.query(
    ContactsContract.Contacts.CONTENT_URI,
    projection,
    null,
    null,
    ContactsContract.Contacts.DISPLAY_NAME + " ASC"
)

cursor?.use {

    while (it.moveToNext()) {

        val name = it.getString(
            it.getColumnIndexOrThrow(
                ContactsContract.Contacts.DISPLAY_NAME
            )
        )

        Log.d("Contacts", name)
    }
}
```

Reading contacts requires the appropriate runtime permission, such as `READ_CONTACTS`.

# 🗁 Content Provider vs SQLite Database

A Content Provider and SQLite database serve different architectural purposes.

| Feature | Content Provider | SQLite Database |
|---|---|---|
| Primary role | Data access and sharing interface | Data storage |
| Application boundary | Can expose data across applications | Usually internal to an application |
| URI-based access | Yes | No |
| Query interface | ContentResolver | SQLiteDatabase |
| Permission management | Provider and URI permissions | Application storage permissions and isolation |
| Underlying storage | Can use SQLite or other storage | SQLite |

A Content Provider may use SQLite internally, but SQLite does not require a Content Provider.

# 🗁 Content Provider vs Other Android Components

| Component | Primary purpose |
|---|---|
| Activity | User interface |
| Service | Component-based operations |
| Broadcast Receiver | Respond to broadcast events |
| Content Provider | Manage and expose structured data |

Each component provides a different application capability.

# 🗁 Content Provider Security Best Practices

Content Providers can expose sensitive application data.

Follow these practices when designing a provider:

* Keep internal providers non-exported.
* Use explicit read and write permissions.
* Grant temporary URI permissions when sharing individual resources.
* Validate incoming URIs.
* Validate query projections and selection arguments.
* Avoid exposing unnecessary database columns.
* Use parameterized queries.
* Validate inserted and updated values.
* Enforce access control in every relevant operation.
* Avoid exposing sensitive information through error messages.

Never assume that an incoming Intent or Content URI is trustworthy simply because it uses the expected authority.

# 🗁 Common Content Provider Problems

### 🖆 Provider cannot be found

Possible causes:

* Incorrect authority.
* Incorrect provider class name.
* Missing manifest declaration.
* Provider disabled.
* Application package mismatch.

Recommended approach:

* Verify the manifest.
* Confirm the authority string.
* Check the provider class.
* Inspect package information using ADB.

### 🖆 Permission denied

Possible causes:

* Missing read permission.
* Missing write permission.
* Runtime permission not granted.
* URI permission not granted.
* Provider is not exported.

Recommended approach:

* Review provider permission attributes.
* Request required runtime permissions.
* Grant URI-specific access when appropriate.
* Check whether the provider is intended for external access.

### 🖆 Query returns no records

Possible causes:

* Incorrect Content URI.
* Incorrect selection condition.
* Empty database.
* Incorrect projection.
* Missing access permission.

Recommended approach:

* Verify the URI.
* Inspect query parameters.
* Check the underlying database.
* Review Cursor results.

### 🖆 Cursor is not closed

Possible causes:

* Missing resource cleanup.
* Cursor not managed through `use`.
* Early returns without closing the Cursor.

Recommended approach:

```kotlin
cursor?.use {

    while (it.moveToNext()) {
        // Read records.
    }
}
```

### 🖆 ContentObserver does not receive updates

Possible causes:

* Observer registered with an incorrect URI.
* Incorrect descendant matching.
* Provider does not call `notifyChange()`.
* Observer unregistered too early.

Recommended approach:

* Verify the registered URI.
* Check the `notifyChange()` implementation.
* Review observer lifecycle management.

# 🗁 Debugging Content Providers

ADB can help inspect application packages and provider-related configuration.

### 🖆 Inspect package information

```bash
adb shell dumpsys package com.example.app
```

### 🖆 Inspect installed packages

```bash
adb shell pm list packages
```

### 🖆 Inspect application logs

```bash
adb logcat
```

### 🖆 Inspect provider-related information

```bash
adb shell dumpsys activity providers
```

### 🖆 Test a provider query

Where a suitable shell-accessible provider and permissions are available, Android's content command can be used:

```bash
adb shell content query \
  --uri content://com.example.app.provider/users
```

Provider access depends on the device's security configuration and the shell's permissions.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Custom Content Provider

1. Create a new Android application.
2. Create a SQLite database.
3. Implement a class extending `ContentProvider`.
4. Define a provider authority.
5. Create a Content URI.
6. Implement `query()`.
7. Implement `insert()`.
8. Implement `update()`.
9. Implement `delete()`.
10. Implement `getType()`.
11. Declare the provider in the manifest.

### 🖆 Exercise: Access Provider Data

1. Create a separate client component.
2. Obtain a `ContentResolver`.
3. Query the users collection.
4. Read records through a Cursor.
5. Insert a new record.
6. Update an existing record.
7. Delete a record.
8. Verify the database contents.

### 🖆 Exercise: Implement ContentObserver

1. Create a ContentObserver.
2. Register it for the users URI.
3. Insert a new record.
4. Notify observers after the data changes.
5. Observe the callback.
6. Unregister the observer.

### 🖆 Exercise: Implement Provider Permissions

1. Create a provider with internal access.
2. Configure `android:exported`.
3. Define read and write permissions.
4. Test access from another application.
5. Configure URI-specific permissions.
6. Verify access restrictions.

### 🖆 Exercise: Explore Built-in Providers

1. Query the Contacts Provider.
2. Request the required runtime permission.
3. Retrieve contact identifiers and names.
4. Explore MediaStore.
5. Inspect available columns.
6. Observe how Android controls access to shared data.

# 🗁 Key Takeaways

* A Content Provider manages and exposes structured application data.
* Content URIs identify provider resources.
* ContentResolver is the client-side interface for provider operations.
* ContentProvider implements query, insert, update, delete, and getType.
* UriMatcher helps identify collection and individual record requests.
* ContentValues holds inserted and updated data.
* Cursor represents query results.
* ContentObserver monitors changes to provider data.
* Android provides built-in providers for contacts, media, calendars, and documents.
* Provider permissions and URI grants control data access.
* A Content Provider can use SQLite or another storage mechanism internally.

# 🗁 Knowledge Check

1. What is a Content Provider?
2. Why does Android use Content URIs?
3. What is the purpose of ContentResolver?
4. What is the difference between ContentProvider and SQLiteDatabase?
5. What does `query()` return?
6. What is the purpose of ContentValues?
7. How does UriMatcher work?
8. What is the purpose of `getType()`?
9. What is a ContentObserver?
10. How does `notifyChange()` work?
11. What is the difference between provider permissions and URI-specific permissions?
12. Why should internal providers generally use `android:exported="false"`?
13. Which Android component provides access to contacts?
14. How can ADB test an accessible Content Provider?

**You are ready to move on when:** you can implement a custom Content Provider, expose structured data through Content URIs, perform CRUD operations through ContentResolver, observe data changes, and enforce provider access permissions.
