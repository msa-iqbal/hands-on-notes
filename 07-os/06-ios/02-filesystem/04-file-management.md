# iOS File Management

iOS file management covers the operations used to create, read, update, organize, move, copy, and delete files and directories.

Applications use file management APIs to handle user documents, application resources, downloaded content, cached data, and external documents.

Apple provides filesystem functionality primarily through Foundation, including `FileManager`, `URL`, `FileHandle`, and file coordination APIs.

Effective file management requires careful handling of storage locations, permissions, file protection, errors, and resource availability.

# 🗁 File Management Architecture

iOS applications generally interact with filesystem resources through Foundation APIs.

### 🖆 File Management Components

| Component | Responsibility |
|---|---|
| FileManager | Creates, removes, copies, moves, and inspects files |
| URL | Represents file and directory locations |
| FileHandle | Performs file input and output operations |
| FileCoordinator | Coordinates access to shared documents |
| FilePresenter | Observes changes to coordinated files |
| FileManagerDelegate | Receives notifications about selected file operations |

### 🖆 File Management Flow

```mermaid
flowchart TD
    A["iOS Application"]
    B["Foundation APIs"]
    C["FileManager and FileHandle"]
    D["Sandbox and Access Controls"]
    E["Application Filesystem"]
    F["APFS Storage"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

# 🗁 FileManager

`FileManager` is the primary Foundation interface for managing files and directories.

It provides methods for:

* Creating directories.
* Creating files.
* Checking file existence.
* Copying files.
* Moving files.
* Removing files.
* Enumerating directory contents.
* Retrieving filesystem attributes.
* Checking available storage capacity.

### 🖆 Accessing FileManager

```swift
import Foundation

let fileManager = FileManager.default
```

`FileManager.default` provides the shared file manager instance for common filesystem operations.

# 🗁 Working with File URLs

iOS applications should represent filesystem locations using `URL`.

File URLs provide a structured way to identify files and directories without manually constructing absolute paths.

### 🖆 Creating a File URL

```swift
import Foundation

let fileURL = URL(
    fileURLWithPath: "/example/data.txt"
)

print(fileURL.path)
```

For application-managed files, obtain the parent directory through `FileManager` and append the desired filename.

### 🖆 Appending a Filename

```swift
import Foundation

let documentsURL = FileManager.default.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first!

let fileURL = documentsURL.appendingPathComponent("notes.txt")

print(fileURL)
```

### 🖆 Checking Whether a URL Is a File URL

```swift
import Foundation

let fileURL = URL(
    fileURLWithPath: "/example/data.txt"
)

print(fileURL.isFileURL)
```

# 🗁 Directory Management

Directories organize application files into logical structures.

Applications can create nested directories for different data categories.

### 🖆 Creating a Directory

```swift
import Foundation

let fileManager = FileManager.default

let documentsURL = fileManager.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first!

let projectURL = documentsURL.appendingPathComponent(
    "Projects",
    isDirectory: true
)

try fileManager.createDirectory(
    at: projectURL,
    withIntermediateDirectories: true
)
```

The `withIntermediateDirectories` parameter allows the creation of missing parent directories.

### 🖆 Checking Directory Existence

```swift
import Foundation

let directoryURL = FileManager.default.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first!

let projectURL = directoryURL.appendingPathComponent("Projects")

var isDirectory: ObjCBool = false

let exists = FileManager.default.fileExists(
    atPath: projectURL.path,
    isDirectory: &isDirectory
)

if exists && isDirectory.boolValue {
    print("Directory exists")
} else {
    print("Directory does not exist")
}
```

### 🖆 Removing a Directory

```swift
import Foundation

let fileManager = FileManager.default

let directoryURL = fileManager.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first!

let projectURL = directoryURL.appendingPathComponent("Projects")

if fileManager.fileExists(atPath: projectURL.path) {
    try fileManager.removeItem(at: projectURL)
}
```

Removing a directory can also remove its contents. Applications should verify that the target is correct before performing destructive operations.

# 🗁 File Creation

Files can be created using `Data`, `String`, and `FileManager`.

### 🖆 Creating an Empty File

```swift
import Foundation

let fileManager = FileManager.default

let fileURL = fileManager.temporaryDirectory
    .appendingPathComponent("empty.txt")

let created = fileManager.createFile(
    atPath: fileURL.path,
    contents: nil
)

print("Created:", created)
```

### 🖆 Creating a Text File

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("notes.txt")

let content = "Learning iOS file management"

try content.write(
    to: fileURL,
    atomically: true,
    encoding: .utf8
)
```

### 🖆 Creating a Binary File

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("data.bin")

let binaryData = Data([10, 20, 30, 40, 50])

try binaryData.write(to: fileURL)
```

# 🗁 Reading Files

File contents can be read using Foundation APIs.

### 🖆 Reading Text Files

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("notes.txt")

let content = try String(
    contentsOf: fileURL,
    encoding: .utf8
)

print(content)
```

### 🖆 Reading Binary Files

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("data.bin")

let data = try Data(contentsOf: fileURL)

print(data)
```

### 🖆 Checking Before Reading

```swift
import Foundation

let fileManager = FileManager.default

let fileURL = fileManager.temporaryDirectory
    .appendingPathComponent("notes.txt")

if fileManager.fileExists(atPath: fileURL.path) {
    do {
        let content = try String(
            contentsOf: fileURL,
            encoding: .utf8
        )

        print(content)
    } catch {
        print("Reading failed:", error)
    }
} else {
    print("File not found")
}
```

Checking file existence is useful, but applications must still handle errors because filesystem state can change between checking and accessing a resource.

# 🗁 Updating Files

Applications frequently need to modify existing files.

For small files, Foundation provides convenient writing methods.

### 🖆 Replacing File Contents

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("notes.txt")

let updatedContent = "Updated application data"

try updatedContent.write(
    to: fileURL,
    atomically: true,
    encoding: .utf8
)
```

The operation replaces the existing file contents.

### 🖆 Appending Data

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("log.txt")

let newEntry = Data("New log entry\n".utf8)

let handle = try FileHandle(forWritingTo: fileURL)

defer {
    try? handle.close()
}

try handle.seekToEnd()
try handle.write(contentsOf: newEntry)
```

The file must already exist before opening it with `FileHandle(forWritingTo:)`.

### 🖆 Atomic Writing

Atomic writing helps prevent readers from observing a partially written file.

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("configuration.json")

let configuration = """
{
    "theme": "dark",
    "notifications": true
}
"""

try configuration.write(
    to: fileURL,
    atomically: true,
    encoding: .utf8
)
```

Atomic replacement is particularly useful for configuration files and small persistent documents.

# 🗁 Copying Files

Copying creates another file or directory at a different location.

The original resource remains unchanged.

### 🖆 Copying a File

```swift
import Foundation

let fileManager = FileManager.default

let temporaryURL = fileManager.temporaryDirectory

let sourceURL = temporaryURL.appendingPathComponent("source.txt")
let destinationURL = temporaryURL.appendingPathComponent("copy.txt")

try fileManager.copyItem(
    at: sourceURL,
    to: destinationURL
)
```

The destination must not already exist.

### 🖆 Copying a Directory

```swift
import Foundation

let fileManager = FileManager.default

let temporaryURL = fileManager.temporaryDirectory

let sourceDirectory = temporaryURL.appendingPathComponent("Source")
let destinationDirectory = temporaryURL.appendingPathComponent("Backup")

try fileManager.copyItem(
    at: sourceDirectory,
    to: destinationDirectory
)
```

Directory copying can include its contained files and subdirectories.

# 🗁 Moving Files

Moving changes the location of an existing filesystem resource.

Unlike copying, a successful move does not leave a second independent copy at the original location.

### 🖆 Moving a File

```swift
import Foundation

let fileManager = FileManager.default

let temporaryURL = fileManager.temporaryDirectory

let sourceURL = temporaryURL.appendingPathComponent("source.txt")
let destinationURL = temporaryURL.appendingPathComponent("moved.txt")

try fileManager.moveItem(
    at: sourceURL,
    to: destinationURL
)
```

### 🖆 Renaming a File

Renaming can be performed by moving a file to a different URL in the same directory.

```swift
import Foundation

let fileManager = FileManager.default

let directoryURL = fileManager.temporaryDirectory

let oldURL = directoryURL.appendingPathComponent("old-name.txt")
let newURL = directoryURL.appendingPathComponent("new-name.txt")

try fileManager.moveItem(
    at: oldURL,
    to: newURL
)
```

The destination must not already exist.

# 🗁 Deleting Files

Applications can remove files using `FileManager`.

### 🖆 Removing a File

```swift
import Foundation

let fileManager = FileManager.default

let fileURL = fileManager.temporaryDirectory
    .appendingPathComponent("notes.txt")

if fileManager.fileExists(atPath: fileURL.path) {
    try fileManager.removeItem(at: fileURL)
}
```

### 🖆 Removing Multiple Files

```swift
import Foundation

let fileManager = FileManager.default

let directoryURL = fileManager.temporaryDirectory

let filenames = [
    "old-cache.txt",
    "temporary-data.bin",
    "unused-log.txt"
]

for filename in filenames {
    let fileURL = directoryURL.appendingPathComponent(filename)

    do {
        if fileManager.fileExists(atPath: fileURL.path) {
            try fileManager.removeItem(at: fileURL)
        }
    } catch {
        print("Could not remove \(filename):", error)
    }
}
```

Applications should avoid deleting user-generated data without an explicit and appropriate user action.

# 🗁 Directory Enumeration

Directory enumeration allows applications to discover files and subdirectories.

### 🖆 Listing Directory Contents

```swift
import Foundation

let fileManager = FileManager.default

let documentsURL = fileManager.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first!

let contents = try fileManager.contentsOfDirectory(
    at: documentsURL,
    includingPropertiesForKeys: nil
)

for item in contents {
    print(item.lastPathComponent)
}
```

### 🖆 Recursive Directory Enumeration

```swift
import Foundation

let fileManager = FileManager.default

let documentsURL = fileManager.urls(
    for: .documentDirectory,
    in: .userDomainMask
).first!

if let enumerator = fileManager.enumerator(
    at: documentsURL,
    includingPropertiesForKeys: [
        .isDirectoryKey,
        .fileSizeKey
    ]
) {
    for case let itemURL as URL in enumerator {
        print(itemURL.path)
    }
}
```

Recursive enumeration should be used carefully when directories contain many files.

# 🗁 File Metadata Management

File metadata provides information about a filesystem resource.

### 🖆 Common Metadata

| Attribute | Description |
|---|---|
| Size | File size in bytes |
| Creation Date | Resource creation timestamp |
| Modification Date | Last modification timestamp |
| Type | File or directory classification |
| Permissions | Filesystem access permissions |
| Owner | Resource ownership information |

### 🖆 Reading Metadata

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("notes.txt")

let attributes = try FileManager.default.attributesOfItem(
    atPath: fileURL.path
)

let fileSize = attributes[.size] as? NSNumber
let creationDate = attributes[.creationDate] as? Date
let modificationDate = attributes[.modificationDate] as? Date

print("Size:", fileSize ?? 0)
print("Created:", creationDate as Any)
print("Modified:", modificationDate as Any)
```

### 🖆 URL Resource Values

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("notes.txt")

let values = try fileURL.resourceValues(
    forKeys: [
        .isRegularFileKey,
        .isDirectoryKey,
        .fileSizeKey,
        .contentModificationDateKey
    ]
)

print("Regular File:", values.isRegularFile ?? false)
print("Directory:", values.isDirectory ?? false)
print("Size:", values.fileSize ?? 0)
print("Modified:", values.contentModificationDate as Any)
```

# 🗁 FileHandle

`FileHandle` provides lower-level file input and output operations.

It is useful when an application needs to read or write portions of a file rather than loading the entire resource into memory.

### 🖆 Reading with FileHandle

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("data.bin")

let handle = try FileHandle(forReadingFrom: fileURL)

defer {
    try? handle.close()
}

let data = try handle.readToEnd() ?? Data()

print("Bytes:", data.count)
```

### 🖆 Writing with FileHandle

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("output.txt")

FileManager.default.createFile(
    atPath: fileURL.path,
    contents: Data()
)

let handle = try FileHandle(forWritingTo: fileURL)

defer {
    try? handle.close()
}

try handle.write(
    contentsOf: Data("Hello from FileHandle".utf8)
)
```

### 🖆 Seeking Within a File

File handles can move the current file position.

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("data.bin")

let handle = try FileHandle(forReadingFrom: fileURL)

defer {
    try? handle.close()
}

try handle.seek(toOffset: 0)

let data = try handle.read(upToCount: 10) ?? Data()

print(data)
```

For large files, reading data incrementally can help reduce memory consumption.

# 🗁 File Type Identification

Applications often need to determine the type of a file before processing it.

Modern Apple platforms provide Uniform Type Identifiers (UTType) through the UniformTypeIdentifiers framework.

### 🖆 Using UTType

```swift
import Foundation
import UniformTypeIdentifiers

let fileURL = URL(
    fileURLWithPath: "/example/document.pdf"
)

if let contentType = UTType(filenameExtension: fileURL.pathExtension) {
    print("Type:", contentType.identifier)
    print("Is PDF:", contentType.conforms(to: .pdf))
}
```

UTType provides a structured way to identify content types rather than relying only on filename extensions.

# 🗁 File Protection

iOS supports file-level protection classes that control access to protected file contents.

Applications should choose protection according to data sensitivity and availability requirements.

### 🖆 Configuring File Protection

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("sensitive.txt")

let content = "Protected application information"

try content.write(
    to: fileURL,
    atomically: true,
    encoding: .utf8
)

try FileManager.default.setAttributes(
    [
        .protectionKey: FileProtectionType.complete
    ],
    ofItemAtPath: fileURL.path
)
```

The selected protection class determines when the file can be accessed relative to the device lock state.

# 🗁 File Coordination

File coordination helps multiple processes access shared documents safely.

It is particularly useful when applications work with documents provided by external file providers.

### 🖆 NSFileCoordinator

`NSFileCoordinator` coordinates reading and writing operations involving shared files.

```swift
import Foundation

let fileURL = URL(
    fileURLWithPath: "/path/to/document.txt"
)

let coordinator = NSFileCoordinator()

var coordinationError: NSError?

coordinator.coordinate(
    readingItemAt: fileURL,
    options: [],
    error: &coordinationError
) { coordinatedURL in

    do {
        let content = try String(
            contentsOf: coordinatedURL,
            encoding: .utf8
        )

        print(content)
    } catch {
        print("Reading failed:", error)
    }
}

if let coordinationError {
    print("Coordination failed:", coordinationError)
}
```

File coordination is especially important when working with documents that may be modified by another process.

# 🗁 File Management Error Handling

Filesystem operations can fail for many reasons.

Applications should handle errors rather than assuming every operation succeeds.

### 🖆 Common Filesystem Errors

| Error Condition | Possible Cause |
|---|---|
| File not found | Incorrect URL or deleted resource |
| Permission denied | Missing access authorization |
| File already exists | Destination conflict |
| Storage full | Insufficient available capacity |
| Resource unavailable | External provider or storage issue |
| Invalid file format | Unsupported or corrupted content |
| Coordination failure | Conflicting access or provider error |

### 🖆 Using do-catch

```swift
import Foundation

let fileURL = FileManager.default.temporaryDirectory
    .appendingPathComponent("example.txt")

do {
    try "Example content".write(
        to: fileURL,
        atomically: true,
        encoding: .utf8
    )

    print("File saved successfully")
} catch {
    print("File operation failed:", error.localizedDescription)
}
```

### 🖆 Reusable File Manager Utility

```swift
import Foundation

struct LocalFileManager {
    private let manager = FileManager.default

    func save(
        _ content: String,
        filename: String
    ) throws {
        let directory = manager.urls(
            for: .documentDirectory,
            in: .userDomainMask
        ).first!

        let fileURL = directory.appendingPathComponent(filename)

        try content.write(
            to: fileURL,
            atomically: true,
            encoding: .utf8
        )
    }

    func read(filename: String) throws -> String {
        let directory = manager.urls(
            for: .documentDirectory,
            in: .userDomainMask
        ).first!

        let fileURL = directory.appendingPathComponent(filename)

        return try String(
            contentsOf: fileURL,
            encoding: .utf8
        )
    }

    func delete(filename: String) throws {
        let directory = manager.urls(
            for: .documentDirectory,
            in: .userDomainMask
        ).first!

        let fileURL = directory.appendingPathComponent(filename)

        if manager.fileExists(atPath: fileURL.path) {
            try manager.removeItem(at: fileURL)
        }
    }
}
```

This example demonstrates a reusable abstraction for basic local file operations.

# 🗁 File Management Performance

Efficient file management is important for responsive applications.

### 🖆 Performance Best Practices

* Avoid large synchronous filesystem operations on the main thread.
* Use asynchronous execution for expensive operations.
* Use streaming for large files.
* Avoid repeatedly enumerating large directory trees.
* Cache metadata when appropriate.
* Close file handles after operations.
* Remove unnecessary temporary files.
* Avoid excessive disk writes.
* Use atomic writes for suitable replacement operations.
* Handle storage capacity changes.

# 🗁 Common File Management Problems

| Problem | Cause | Resolution |
|---|---|---|
| File creation fails | Missing directory or insufficient storage | Create parent directory and handle errors |
| File cannot be read | Incorrect URL or authorization | Verify resource location and access |
| Copy operation fails | Destination already exists | Select an unused destination |
| Move operation fails | Invalid destination or access restrictions | Validate both URLs |
| File contents become incomplete | Interrupted or unsafe write | Use appropriate atomic replacement |
| Large file processing is slow | Excessive memory or synchronous I/O | Use incremental processing |
| External document access fails | Missing security-scoped authorization | Start authorized access |
| Shared document conflicts | Concurrent modifications | Use file coordination |

### 🖆 Troubleshooting Workflow

```mermaid
flowchart TD
    A["File Operation Fails"]
    B["Inspect Error"]
    C["Validate File URL"]
    D["Check Resource Existence"]
    E["Verify Authorization"]
    F["Check Storage Capacity"]
    G["Inspect File Protection"]
    H["Apply Corrective Action"]
    I["Retry Operation"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

# 🗁 Practical Exercises

### 🖆 Exercise: Build a File Manager

Create a Swift utility that supports:

* Creating files.
* Reading files.
* Updating file contents.
* Copying files.
* Moving files.
* Renaming files.
* Deleting files.

### 🖆 Exercise: Build a Directory Explorer

Create an application that lists files and directories inside its Documents directory.

Display:

* File name.
* File type.
* File size.
* Modification date.

### 🖆 Exercise: Implement Large File Reading

Create a large test file and process it using `FileHandle`.

Compare memory usage between loading the complete file and reading it incrementally.

### 🖆 Exercise: Implement Safe Document Access

Use a document picker to select an external document.

Read and modify the document using the appropriate security-scoped access and file coordination mechanisms.

# 🗁 Summary

iOS file management provides the operations and APIs required to work with application files and directories.

Important concepts include:

* FileManager and URL.
* Directory creation and enumeration.
* File creation, reading, updating, and deletion.
* Copying, moving, and renaming.
* FileHandle.
* Metadata and file type identification.
* File protection.
* File coordination.
* Error handling and performance optimization.

Understanding these operations helps developers build reliable file-management features while respecting iOS storage and security boundaries.

# 🗁 Further Learning

* FileManager: <https://developer.apple.com/documentation/foundation/filemanager>
* URL: <https://developer.apple.com/documentation/foundation/url>
* FileHandle: <https://developer.apple.com/documentation/foundation/filehandle>
* File Coordination: <https://developer.apple.com/documentation/foundation/nsfilecoordinator>
* Uniform Type Identifiers: <https://developer.apple.com/documentation/uniformtypeidentifiers>
* Document Picker: <https://developer.apple.com/documentation/uikit/uidocumentpicker>
* Apple Platform Security: <https://support.apple.com/guide/security/welcome/web>
