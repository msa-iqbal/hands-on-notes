# iOS Storage

iOS storage refers to the mechanisms used to save, retrieve, organize, and manage application data.

Applications commonly store:

* User preferences and settings.
* Authentication information.
* Structured application data.
* Documents and files.
* Images and media.
* Cached network responses.
* Temporary files.
* Database records.

Choosing the correct storage mechanism is important for application performance, security, data integrity, and maintainability.

# 🗁 iOS Storage Overview

iOS provides several storage technologies for different data requirements.

### 🖆 Storage Mechanisms

| Storage Technology | Primary Purpose |
|---|---|
| UserDefaults | Simple preferences and settings |
| Keychain | Passwords, tokens, and sensitive credentials |
| FileManager | Files and directories |
| SwiftData | Persistent application models |
| Core Data | Object graph management and persistence |
| SQLite | Relational database storage |
| URLCache | HTTP response caching |
| NSCache | Temporary in-memory caching |
| iCloud | Cloud synchronization and storage |
| Core Spotlight | Search indexing |

### 🖆 Storage Selection

```mermaid
flowchart TD
    A["Application Data"] --> B{"Data Type"}
    B -->|"Simple Preferences"| C["UserDefaults"]
    B -->|"Sensitive Credentials"| D["Keychain"]
    B -->|"Documents and Media"| E["FileManager"]
    B -->|"Structured Models"| F["SwiftData or Core Data"]
    B -->|"Relational Data"| G["SQLite"]
    B -->|"Temporary Cache"| H["NSCache or URLCache"]
    B -->|"Cloud Synchronization"| I["iCloud"]
```

# 🗁 Application Sandbox

Every iOS application runs inside its own sandbox.

The sandbox isolates application files and resources from other applications.

An application normally cannot access another application's private container.

### 🖆 Sandbox Directory Structure

A typical application container contains:

```text
Application/
├── Documents/
├── Library/
│   ├── Application Support/
│   ├── Caches/
│   └── Preferences/
└── tmp/
```

| Directory | Purpose |
|---|---|
| Documents | User-generated files and documents |
| Library/Application Support | Application-managed persistent data |
| Library/Caches | Re-creatable cached data |
| Library/Preferences | System-managed application preferences |
| tmp | Temporary files |

The actual container path is assigned by iOS and can change between installations.

### 🖆 Documents Directory

The Documents directory is appropriate for user-generated content that should remain available across application launches.

Examples:

* Exported reports.
* Downloaded documents intended for offline access.
* User-created files.
* Saved project data.

### 🖆 Application Support Directory

Application Support is appropriate for internal application data that users do not normally manage directly.

Examples:

* Local databases.
* Application configuration files.
* Internal data models.
* Persistent application resources.

### 🖆 Caches Directory

The Caches directory stores data that can be recreated when necessary.

Examples:

* Downloaded images.
* Temporary API responses.
* Thumbnail images.
* Cached content.

iOS may remove cached files when storage space is needed.

### 🖆 Temporary Directory

The temporary directory stores short-lived files.

Examples:

* Intermediate downloads.
* Temporary exports.
* Processing files.

Applications should remove temporary files when they are no longer needed.

# 🗁 FileManager

`FileManager` provides APIs for creating, reading, writing, moving, copying, and deleting files and directories.

It is the primary Foundation interface for filesystem operations.

### 🖆 Access the Documents Directory

```swift
import Foundation

let fileManager = FileManager.default

if let documentsURL = fileManager.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first {

    print(documentsURL.path)
}
```

### 🖆 Access Application Support

```swift
import Foundation

let fileManager = FileManager.default

if let applicationSupportURL = fileManager.urls(
    for: .applicationSupportDirectory,
    in: .userDomainMask
).first {

    print(applicationSupportURL.path)
}
```

### 🖆 Create a Directory

```swift
import Foundation

let fileManager = FileManager.default

do {
    let directoryURL = fileManager.urls(
        for: .applicationSupportDirectory,
        in: .userDomainMask
    )[0]

    let databaseDirectory = directoryURL.appendingPathComponent(
        "Database",
        isDirectory: true
    )

    try fileManager.createDirectory(
        at: databaseDirectory,
        withIntermediateDirectories: true
    )

    print("Directory created")

} catch {
    print("Directory creation failed:", error)
}
```

### 🖆 Check Whether a File Exists

```swift
import Foundation

let fileManager = FileManager.default

let fileURL = URL(
    fileURLWithPath: "/path/to/file.txt"
)

if fileManager.fileExists(atPath: fileURL.path) {
    print("File exists")
} else {
    print("File does not exist")
}
```

In production code, construct file URLs from the application's container directories rather than hardcoding container paths.

### 🖆 Write a Text File

```swift
import Foundation

let content = "Hello, iOS Storage!"

if let documentsURL = FileManager.default.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first {

    let fileURL = documentsURL.appendingPathComponent(
        "notes.txt"
    )

    do {
        try content.write(
            to: fileURL,
            atomically: true,
            encoding: .utf8
        )

        print("File saved")

    } catch {
        print("Write failed:", error)
    }
}
```

### 🖆 Read a Text File

```swift
import Foundation

if let documentsURL = FileManager.default.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first {

    let fileURL = documentsURL.appendingPathComponent(
        "notes.txt"
    )

    do {
        let content = try String(
            contentsOf: fileURL,
            encoding: .utf8
        )

        print(content)

    } catch {
        print("Read failed:", error)
    }
}
```

### 🖆 Delete a File

```swift
import Foundation

let fileManager = FileManager.default

if let documentsURL = fileManager.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first {

    let fileURL = documentsURL.appendingPathComponent(
        "notes.txt"
    )

    do {
        if fileManager.fileExists(atPath: fileURL.path) {
            try fileManager.removeItem(at: fileURL)
            print("File deleted")
        }

    } catch {
        print("Delete failed:", error)
    }
}
```

# 🗁 UserDefaults

`UserDefaults` stores small amounts of configuration and preference data.

It is commonly used for:

* Theme preferences.
* Language selection.
* Notification preferences.
* Onboarding completion.
* Simple application settings.

It is not designed for large files, complex relational data, or sensitive credentials.

### 🖆 Store Values

```swift
import Foundation

let defaults = UserDefaults.standard

defaults.set("Muhammad", forKey: "username")
defaults.set(true, forKey: "darkMode")
defaults.set(25, forKey: "fontSize")
defaults.set(3.14, forKey: "scale")
```

### 🖆 Retrieve Values

```swift
let username = UserDefaults.standard.string(
    forKey: "username"
)

let darkMode = UserDefaults.standard.bool(
    forKey: "darkMode"
)

let fontSize = UserDefaults.standard.integer(
    forKey: "fontSize"
)

let scale = UserDefaults.standard.double(
    forKey: "scale"
)
```

### 🖆 Remove a Preference

```swift
UserDefaults.standard.removeObject(
    forKey: "username"
)
```

### 🖆 Store an Array

```swift
let languages = [
    "Swift",
    "Kotlin",
    "JavaScript"
]

UserDefaults.standard.set(
    languages,
    forKey: "languages"
)
```

Retrieve it:

```swift
let languages = UserDefaults.standard.stringArray(
    forKey: "languages"
) ?? []
```

### 🖆 UserDefaults with Codable

Codable provides a convenient way to encode simple model data before storing it in UserDefaults.

```swift
import Foundation

struct UserSettings: Codable {
    var username: String
    var notificationsEnabled: Bool
}

let settings = UserSettings(
    username: "Muhammad",
    notificationsEnabled: true
)

let encoder = JSONEncoder()

if let encoded = try? encoder.encode(settings) {
    UserDefaults.standard.set(
        encoded,
        forKey: "userSettings"
    )
}
```

Retrieve the model:

```swift
let decoder = JSONDecoder()

if let data = UserDefaults.standard.data(
    forKey: "userSettings"
),
let settings = try? decoder.decode(
    UserSettings.self,
    from: data
) {

    print(settings.username)
}
```

For larger or frequently changing datasets, use a database or dedicated file storage.

# 🗁 AppStorage

`@AppStorage` is a SwiftUI property wrapper that connects a property to UserDefaults.

It automatically updates the interface when the stored value changes.

### 🖆 Basic AppStorage Example

```swift
import SwiftUI

struct SettingsView: View {

    @AppStorage("username")
    private var username = ""

    @AppStorage("darkMode")
    private var darkMode = false

    var body: some View {

        Form {

            TextField(
                "Username",
                text: $username
            )

            Toggle(
                "Dark Mode",
                isOn: $darkMode
            )
        }
    }
}
```

The property values are persisted automatically through UserDefaults.

# 🗁 Keychain

Keychain Services provides secure storage for sensitive information.

It is suitable for:

* Authentication tokens.
* Passwords.
* Private keys.
* Cryptographic keys.
* Other sensitive credentials.

Sensitive credentials should not be stored in UserDefaults or ordinary application files without an appropriate security design.

### 🖆 Keychain Services Overview

```mermaid
flowchart TD
    A["Application"] --> B["Keychain Services API"]
    B --> C["Security Framework"]
    C --> D["Encrypted Keychain Storage"]
    D --> E["Protected Credentials"]
```

### 🖆 Import Security Framework

```swift
import Security
```

### 🖆 Save a Value in Keychain

```swift
import Foundation
import Security

func saveToKeychain(
    key: String,
    value: String
) -> OSStatus {

    let data = Data(value.utf8)

    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrAccount as String: key,
        kSecValueData as String: data
    ]

    SecItemDelete(query as CFDictionary)

    return SecItemAdd(
        query as CFDictionary,
        nil
    )
}
```

### 🖆 Retrieve a Keychain Value

```swift
import Foundation
import Security

func readFromKeychain(
    key: String
) -> String? {

    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrAccount as String: key,
        kSecReturnData as String: true,
        kSecMatchLimit as String: kSecMatchLimitOne
    ]

    var result: CFTypeRef?

    let status = SecItemCopyMatching(
        query as CFDictionary,
        &result
    )

    guard status == errSecSuccess,
          let data = result as? Data else {
        return nil
    }

    return String(
        data: data,
        encoding: .utf8
    )
}
```

### 🖆 Delete a Keychain Value

```swift
import Foundation
import Security

func deleteFromKeychain(
    key: String
) -> OSStatus {

    let query: [String: Any] = [
        kSecClass as String: kSecClassGenericPassword,
        kSecAttrAccount as String: key
    ]

    return SecItemDelete(
        query as CFDictionary
    )
}
```

### 🖆 Keychain Accessibility

Keychain items can be configured with different accessibility levels.

Examples include:

| Accessibility | Behavior |
|---|---|
| `kSecAttrAccessibleWhenUnlocked` | Accessible while the device is unlocked |
| `kSecAttrAccessibleAfterFirstUnlock` | Accessible after the first unlock following device restart |
| `kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly` | Requires a device passcode and remains device-specific |

The correct accessibility level depends on the application's security and background access requirements.

# 🗁 Codable and JSON Storage

Swift's `Codable` protocol makes it easier to convert Swift data models into formats such as JSON.

It is useful for storing structured data in files and exchanging data with APIs.

### 🖆 Define a Codable Model

```swift
import Foundation

struct User: Codable {

    let id: Int
    let name: String
    let email: String
}
```

### 🖆 Encode JSON

```swift
let user = User(
    id: 1,
    name: "Muhammad",
    email: "user@example.com"
)

let encoder = JSONEncoder()

encoder.outputFormatting = .prettyPrinted

do {
    let jsonData = try encoder.encode(user)

    print(
        String(
            decoding: jsonData,
            as: UTF8.self
        )
    )

} catch {
    print("Encoding failed:", error)
}
```

### 🖆 Decode JSON

```swift
let decoder = JSONDecoder()

do {
    let decodedUser = try decoder.decode(
        User.self,
        from: jsonData
    )

    print(decodedUser.name)

} catch {
    print("Decoding failed:", error)
}
```

### 🖆 Save JSON to a File

```swift
import Foundation

func saveUser(
    _ user: User,
    to fileURL: URL
) throws {

    let data = try JSONEncoder().encode(user)

    try data.write(
        to: fileURL,
        options: .atomic
    )
}
```

### 🖆 Load JSON from a File

```swift
func loadUser(
    from fileURL: URL
) throws -> User {

    let data = try Data(contentsOf: fileURL)

    return try JSONDecoder().decode(
        User.self,
        from: data
    )
}
```

# 🗁 SwiftData

SwiftData is Apple's modern persistence framework for Swift applications.

It provides a declarative approach to defining models and managing persistent data.

SwiftData integrates with SwiftUI and supports features such as:

* Persistent model storage.
* Model relationships.
* Queries.
* Sorting and filtering.
* Model updates and deletion.
* Migration support.

### 🖆 Define a SwiftData Model

```swift
import SwiftData

@Model
class TaskItem {

    var title: String
    var isCompleted: Bool
    var createdAt: Date

    init(
        title: String,
        isCompleted: Bool = false
    ) {

        self.title = title
        self.isCompleted = isCompleted
        self.createdAt = Date()
    }
}
```

### 🖆 Configure ModelContainer

```swift
import SwiftUI
import SwiftData

@main
struct MyApplication: App {

    var body: some Scene {

        WindowGroup {
            ContentView()
        }
        .modelContainer(
            for: TaskItem.self
        )
    }
}
```

`modelContainer` provides the model persistence environment to the application.

### 🖆 Insert a Record

```swift
import SwiftUI
import SwiftData

struct ContentView: View {

    @Environment(\.modelContext)
    private var modelContext

    var body: some View {

        Button("Add Task") {

            let task = TaskItem(
                title: "Learn SwiftData"
            )

            modelContext.insert(task)
        }
    }
}
```

### 🖆 Query Records

```swift
import SwiftUI
import SwiftData

struct TaskListView: View {

    @Query(
        sort: \TaskItem.createdAt,
        order: .reverse
    )
    private var tasks: [TaskItem]

    var body: some View {

        List(tasks) { task in

            Text(task.title)
        }
    }
}
```

### 🖆 Update a Record

SwiftData tracks changes to persistent model instances.

```swift
func completeTask(_ task: TaskItem) {

    task.isCompleted = true
}
```

### 🖆 Delete a Record

```swift
@Environment(\.modelContext)
private var modelContext

func deleteTask(_ task: TaskItem) {

    modelContext.delete(task)
}
```

### 🖆 Filter Records

```swift
import SwiftData
import SwiftUI

struct CompletedTasksView: View {

    @Query(
        filter: #Predicate<TaskItem> {
            $0.isCompleted == true
        }
    )
    private var completedTasks: [TaskItem]

    var body: some View {

        List(completedTasks) { task in
            Text(task.title)
        }
    }
}
```

# 🗁 Core Data

Core Data is Apple's established framework for managing object graphs and persistent data.

It supports:

* Object modeling.
* Relationships.
* Fetch requests.
* Sorting and filtering.
* Change tracking.
* Persistence.
* Data migration.
* Large datasets.

Core Data is not simply a relational database abstraction. It manages an object graph and can use different persistent storage configurations.

### 🖆 Core Data Architecture

```mermaid
flowchart TD
    A["Application"] --> B["Managed Object Context"]
    B --> C["Persistent Store Coordinator"]
    C --> D["Persistent Store"]
    D --> E["SQLite or Other Store"]
    B --> F["Managed Objects"]
    F --> G["Application Models"]
```

### 🖆 Core Data Components

| Component | Responsibility |
|---|---|
| NSManagedObject | Represents a managed model object |
| NSManagedObjectContext | Manages object changes and operations |
| NSPersistentContainer | Configures the Core Data stack |
| NSPersistentStoreCoordinator | Coordinates persistent storage |
| NSFetchRequest | Retrieves managed objects |
| NSManagedObjectModel | Defines the data model |

### 🖆 Initialize Core Data

```swift
import CoreData

class PersistenceController {

    static let shared = PersistenceController()

    let container: NSPersistentContainer

    init() {

        container = NSPersistentContainer(
            name: "MyDatabase"
        )

        container.loadPersistentStores {
            _, error in

            if let error = error {
                fatalError(
                    "Core Data loading failed: \(error)"
                )
            }
        }
    }
}
```

The model name must match the application's Core Data model configuration.

### 🖆 Insert a Record

Assume the Core Data model contains an entity named `Person` with a `name` attribute.

```swift
let context = PersistenceController.shared
    .container.viewContext

let person = Person(context: context)

person.name = "Muhammad"

do {
    try context.save()
    print("Person saved")

} catch {
    print("Save failed:", error)
}
```

### 🖆 Fetch Records

```swift
let context = PersistenceController.shared
    .container.viewContext

let request: NSFetchRequest<Person> = Person.fetchRequest()

do {
    let people = try context.fetch(request)

    for person in people {
        print(person.name ?? "")
    }

} catch {
    print("Fetch failed:", error)
}
```

### 🖆 Delete a Record

```swift
context.delete(person)

do {
    try context.save()

} catch {
    print("Delete failed:", error)
}
```

# 🗁 SQLite

SQLite is a lightweight relational database engine.

It stores structured information in a single database file.

SQLite is useful when applications require direct SQL queries, relational tables, indexes, transactions, and fine-grained database control.

### 🖆 SQLite Features

* Lightweight database engine.
* Relational data model.
* SQL support.
* Transactions.
* Indexes.
* Foreign keys.
* Local database storage.
* No separate database server required.

### 🖆 SQLite Database Structure

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS {
        integer id PK
        string name
        string email
    }
    ORDERS {
        integer id PK
        integer user_id FK
        decimal total
    }
```

### 🖆 Create a Database Table

Example SQL:

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT UNIQUE
);
```

### 🖆 Insert a Record

```sql
INSERT INTO users (name, email)
VALUES ('Muhammad', 'user@example.com');
```

### 🖆 Retrieve Records

```sql
SELECT id, name, email
FROM users;
```

### 🖆 Update a Record

```sql
UPDATE users
SET name = 'Updated Name'
WHERE id = 1;
```

### 🖆 Delete a Record

```sql
DELETE FROM users
WHERE id = 1;
```

Swift applications can access SQLite using the SQLite C API or a suitable Swift library.

### 🖆 SQLite with Swift

The following example uses the `SQLite3` module.

```swift
import SQLite3
import Foundation

var database: OpaquePointer?

let databaseURL = FileManager.default
    .urls(
        for: .documentDirectory,
        in: .userDomainMask
    )[0]
    .appendingPathComponent("app.sqlite")

if sqlite3_open(
    databaseURL.path,
    &database
) == SQLITE_OK {

    print("Database opened")

} else {

    print("Database connection failed")
}
```

### 🖆 Create a Table Using Swift

```swift
let createTableSQL = """
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL
);
"""

var statement: OpaquePointer?

if sqlite3_prepare_v2(
    database,
    createTableSQL,
    -1,
    &statement,
    nil
) == SQLITE_OK {

    if sqlite3_step(statement) == SQLITE_DONE {
        print("Table created")
    }
}

sqlite3_finalize(statement)
```

For production applications, use prepared statements with bound parameters rather than building SQL queries through string interpolation.

# 🗁 File Storage and Media

Applications frequently need to store images, videos, PDFs, and other files.

`FileManager` provides the basic filesystem operations.

### 🖆 Save Image Data

```swift
import UIKit

func saveImage(
    _ image: UIImage,
    filename: String
) throws {

    guard let data = image.jpegData(
        compressionQuality: 0.8
    ) else {
        return
    }

    let documentsURL = FileManager.default.urls(
        for: .documentDirectory,
        in: .userDomainMask
    )[0]

    let fileURL = documentsURL.appendingPathComponent(
        filename
    )

    try data.write(
        to: fileURL,
        options: .atomic
    )
}
```

### 🖆 Load an Image

```swift
import UIKit

func loadImage(
    filename: String
) -> UIImage? {

    let documentsURL = FileManager.default.urls(
        for: .documentDirectory,
        in: .userDomainMask
    )[0]

    let fileURL = documentsURL.appendingPathComponent(
        filename
    )

    guard let data = try? Data(
        contentsOf: fileURL
    ) else {
        return nil
    }

    return UIImage(data: data)
}
```

### 🖆 File Size

```swift
import Foundation

func fileSize(at url: URL) -> Int64? {

    guard let attributes = try? FileManager.default
        .attributesOfItem(atPath: url.path) else {
        return nil
    }

    return attributes[.size] as? Int64
}
```

### 🖆 Large File Handling

For large files:

* Avoid loading entire files into memory unnecessarily.
* Use streaming APIs where appropriate.
* Process files in manageable chunks.
* Release temporary resources.
* Handle disk space errors.
* Validate file formats and sizes.
* Use background URL sessions for suitable network transfers.

# 🗁 File Protection

iOS provides file protection mechanisms that help protect files while the device is locked.

The protection level should match the application's security requirements.

### 🖆 File Protection Options

| Protection Level | Behavior |
|---|---|
| `complete` | File is accessible only while the device is unlocked |
| `completeUnlessOpen` | Existing open files can remain accessible after locking |
| `completeUntilFirstUserAuthentication` | File becomes accessible after the first unlock following restart |
| `none` | No additional file protection class is applied |

### 🖆 Apply File Protection

```swift
import Foundation

func saveProtectedFile(
    content: String,
    to url: URL
) throws {

    try content.write(
        to: url,
        atomically: true,
        encoding: .utf8
    )

    try FileManager.default.setAttributes(
        [
            .protectionKey:
                FileProtectionType.complete
        ],
        ofItemAtPath: url.path
    )
}
```

The chosen protection class affects whether background operations can access the file while the device is locked.

# 🗁 Caching

Caching temporarily stores frequently accessed data to reduce network requests, disk operations, and processing time.

iOS provides multiple caching mechanisms.

### 🖆 NSCache

`NSCache` stores objects in memory and can automatically evict them under memory pressure.

```swift
import Foundation

let imageCache = NSCache<NSString, NSData>()

func cacheImage(
    data: Data,
    key: String
) {

    imageCache.setObject(
        data as NSData,
        forKey: key as NSString
    )
}

func retrieveCachedImage(
    key: String
) -> Data? {

    imageCache.object(
        forKey: key as NSString
    ) as Data?
}
```

### 🖆 URLCache

`URLCache` provides caching for URL loading requests.

```swift
import Foundation

let memoryCapacity = 20 * 1024 * 1024
let diskCapacity = 100 * 1024 * 1024

let cache = URLCache(
    memoryCapacity: memoryCapacity,
    diskCapacity: diskCapacity
)

let configuration = URLSessionConfiguration.default

configuration.urlCache = cache
configuration.requestCachePolicy =
    .useProtocolCachePolicy

let session = URLSession(
    configuration: configuration
)
```

The server's HTTP caching headers and the request's cache policy influence how responses are cached.

### 🖆 Caching Best Practices

* Cache only data that can be recreated.
* Define appropriate cache policies.
* Avoid unnecessary duplication.
* Respect memory pressure.
* Consider disk storage limits.
* Invalidate stale data.
* Avoid caching sensitive information without appropriate protection.

# 🗁 iCloud Storage

iCloud provides cloud-based storage and synchronization services.

Depending on the application requirements, developers can use:

* iCloud Documents.
* CloudKit.
* iCloud Key-Value Storage.
* Core Data with CloudKit integration.

### 🖆 CloudKit

CloudKit allows applications to store and synchronize structured data through Apple's cloud infrastructure.

### 🖆 CloudKit Architecture

```mermaid
flowchart TD
    A["iOS Application"] --> B["CloudKit Framework"]
    B --> C["CloudKit Container"]
    C --> D["Private Database"]
    C --> E["Public Database"]
    C --> F["Shared Database"]
    D --> G["User's iCloud Data"]
    E --> H["Public Application Data"]
    F --> I["Shared Records"]
```

### 🖆 CloudKit Database Types

| Database | Purpose |
|---|---|
| Private Database | Data belonging to the current iCloud user |
| Public Database | Data shared across application users |
| Shared Database | Records shared with the current user |

CloudKit requires appropriate capabilities, container configuration, and iCloud account availability.

Applications should also handle synchronization conflicts and offline conditions.

# 🗁 SwiftUI Storage Integration

SwiftUI integrates with several storage technologies through property wrappers and environment values.

### 🖆 AppStorage

Use `@AppStorage` for preferences.

```swift
import SwiftUI

struct ThemeSettings: View {

    @AppStorage("darkMode")
    private var darkMode = false

    var body: some View {

        Toggle(
            "Dark Mode",
            isOn: $darkMode
        )
    }
}
```

### 🖆 SceneStorage

Use `@SceneStorage` for lightweight scene-specific restoration information.

```swift
import SwiftUI

struct EditorView: View {

    @SceneStorage("editorText")
    private var editorText = ""

    var body: some View {

        TextEditor(text: $editorText)
    }
}
```

### 🖆 SwiftData Integration

```swift
import SwiftUI
import SwiftData

struct TaskView: View {

    @Environment(\.modelContext)
    private var modelContext

    @Query
    private var tasks: [TaskItem]

    var body: some View {

        NavigationStack {

            List(tasks) { task in
                Text(task.title)
            }
            .navigationTitle("Tasks")
            .toolbar {

                Button("Add") {

                    let task = TaskItem(
                        title: "New Task"
                    )

                    modelContext.insert(task)
                }
            }
        }
    }
}
```

# 🗁 Data Migration

Data migration is the process of changing an existing storage structure while preserving user data.

Migration becomes necessary when:

* Database schemas change.
* New fields are introduced.
* Existing fields are renamed.
* Relationships change.
* Application data formats evolve.

### 🖆 Migration Workflow

```mermaid
flowchart TD
    A["Existing Stored Data"] --> B["Detect Schema Version"]
    B --> C["Determine Migration Strategy"]
    C --> D["Transform Existing Data"]
    D --> E["Validate Migrated Data"]
    E --> F["Save New Data"]
    F --> G["Application Uses Updated Schema"]
```

### 🖆 Migration Best Practices

* Maintain clear schema versions.
* Back up important data where appropriate.
* Test migrations using realistic datasets.
* Avoid destructive changes without a migration strategy.
* Validate migrated records.
* Consider partially completed migrations.
* Preserve compatibility where required.

SwiftData and Core Data provide migration facilities for supported model changes. More complex migrations may require explicit migration plans or custom migration logic.

# 🗁 Storage Security Best Practices

* Store credentials in Keychain.
* Do not store passwords in UserDefaults.
* Apply appropriate file protection.
* Validate imported files.
* Avoid exposing private data in logs.
* Use encrypted network communication.
* Protect database files containing sensitive information.
* Restrict file access to the required directories.
* Handle backup and synchronization requirements carefully.
* Remove sensitive data when it is no longer needed.
* Follow data retention requirements.

# 🗁 Storage Performance Best Practices

* Use databases for frequently queried structured data.
* Use UserDefaults only for small preferences.
* Avoid synchronous disk operations on the main thread.
* Use caching for frequently accessed resources.
* Process large files efficiently.
* Use appropriate database indexes.
* Avoid unnecessary serialization and deserialization.
* Perform expensive storage operations asynchronously.
* Monitor disk usage and memory consumption.

# 🗁 Common Storage Problems

### 🖆 File Not Found

Possible causes:

* Incorrect file URL.
* File was deleted.
* Application container changed.
* Incorrect directory selection.
* File was not saved successfully.

Use container directory APIs and verify file operations.

### 🖆 Data Not Persisting

Possible causes:

* Changes were not saved.
* Incorrect UserDefaults key.
* Database context was not saved.
* File write operation failed.
* Data was stored in a temporary directory.

Check the persistence operation and handle errors.

### 🖆 Keychain Retrieval Fails

Possible causes:

* Incorrect account identifier.
* Incorrect service identifier.
* Keychain item does not exist.
* Accessibility requirements are not satisfied.
* Device authentication state prevents access.

Check the returned OSStatus value and Keychain query attributes.

### 🖆 Database Migration Failure

Possible causes:

* Unsupported schema changes.
* Incorrect migration configuration.
* Invalid existing records.
* Incompatible relationships.
* Incomplete migration logic.

Test migration paths using copies of existing database files.

# 🗁 Storage Technology Comparison

| Technology | Data Type | Persistence | Typical Use |
|---|---|---|---|
| UserDefaults | Simple values | Persistent | Preferences |
| Keychain | Credentials | Secure persistent storage | Authentication |
| FileManager | Files | Persistent | Documents and media |
| SwiftData | Structured models | Persistent | Modern data-driven applications |
| Core Data | Object graphs | Persistent | Complex data models |
| SQLite | Relational records | Persistent | SQL-based storage |
| NSCache | Objects | Temporary | In-memory caching |
| URLCache | HTTP responses | Memory and disk | Network caching |
| iCloud | Cloud data | Cloud-backed | Synchronization |

# 🗁 Summary

iOS provides multiple storage mechanisms designed for different application requirements.

The most important concepts include:

* Application sandbox.
* FileManager.
* UserDefaults.
* AppStorage.
* Keychain.
* Codable and JSON.
* SwiftData.
* Core Data.
* SQLite.
* File protection.
* Caching.
* iCloud and CloudKit.
* Data migration.
* Storage security and performance.

Choosing the appropriate storage technology helps build reliable, secure, and maintainable iOS applications.
