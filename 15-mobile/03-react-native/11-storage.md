# React Native Storage

Storage allows React Native applications to save, retrieve, update, and delete data on a mobile device.

Mobile applications need persistent storage for user preferences, authentication credentials, cached API responses, application settings, offline data, images, documents, and structured records.

React Native provides several storage approaches through JavaScript APIs, native platform capabilities, and third-party libraries.

Common storage use cases include:

* Saving application preferences.
* Storing authentication tokens.
* Persisting user settings.
* Caching API responses.
* Saving structured application data.
* Managing offline information.
* Storing images and documents.
* Managing local databases.
* Encrypting sensitive information.
* Synchronizing local and remote data.

Understanding storage mechanisms is essential for developing reliable applications that work across application restarts and offline environments.

# 🗁 Understanding Mobile Storage

Mobile storage refers to the different mechanisms available for saving application data on a device.

Storage mechanisms differ in:

* Data structure.
* Persistence.
* Security.
* Performance.
* Capacity.
* Query capabilities.
* Platform integration.

A typical React Native storage architecture:

```mermaid
flowchart TD
    A["React Native Application"] --> B["Storage Layer"]
    B --> C["Key-Value Storage"]
    B --> D["Secure Storage"]
    B --> E["File System"]
    B --> F["Local Database"]
    C --> G["Application Preferences"]
    D --> H["Authentication Credentials"]
    E --> I["Images and Documents"]
    F --> J["Structured Application Data"]
```

# 🗁 Types of Mobile Storage

| Storage Type | Purpose | Examples |
|---|---|---|
| Key-value storage | Simple persistent values | AsyncStorage |
| Secure storage | Sensitive credentials | Keychain, Keystore |
| File storage | Files and documents | Expo FileSystem |
| Relational database | Structured records | SQLite |
| Object database | Application objects | Realm |
| In-memory storage | Temporary runtime data | JavaScript variables |
| Cache storage | Frequently accessed data | TanStack Query cache |

Choosing the correct storage mechanism depends on the application's data requirements.

# 🗁 In-Memory Storage

In-memory storage keeps data in application memory while the application is running.

Examples include:

* JavaScript variables.
* React state.
* Context API.
* Redux state.
* Zustand stores.

Example:

```tsx
import React, {
  useState
} from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return null;
}
```

In-memory data is generally lost when the application process terminates.

Use it for temporary application state rather than persistent information.

# 🗁 Persistent Storage

Persistent storage preserves information beyond the lifetime of the current application process.

Examples:

* User preferences.
* Application configuration.
* Cached records.
* Saved drafts.
* Authentication information.
* Offline data.

The appropriate storage mechanism depends on whether the information is sensitive, structured, or file-based.

# 🗁 AsyncStorage

AsyncStorage is an asynchronous, persistent, unencrypted key-value storage library for React Native.

It is suitable for storing relatively small amounts of non-sensitive application data.

Common use cases:

* Theme preferences.
* Language settings.
* Onboarding completion.
* Application configuration.
* Non-sensitive cached information.

Install:

```bash
npm install @react-native-async-storage/async-storage
```

For iOS projects, install the native dependencies:

```bash
cd ios
pod install
cd ..
```

# 🗁 AsyncStorage Basic Operations

Import AsyncStorage:

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';
```

**Save data**

```tsx
await AsyncStorage.setItem(
  'username',
  'Muhammad'
);
```

**Retrieve data**

```tsx
const username = await AsyncStorage.getItem(
  'username'
);

console.log(username);
```

**Remove data**

```tsx
await AsyncStorage.removeItem(
  'username'
);
```

**Clear all application storage managed by AsyncStorage**

```tsx
await AsyncStorage.clear();
```

Use `clear()` carefully because it removes all AsyncStorage entries belonging to the application.

# 🗁 Storing JSON Data

AsyncStorage stores string values.

JavaScript objects must be serialized before storage.

Example:

```tsx
const user = {
  id: 1,
  name: 'Muhammad',
  email: 'user@example.com'
};

await AsyncStorage.setItem(
  'user',
  JSON.stringify(user)
);
```

Retrieve the object:

```tsx
const storedUser = await AsyncStorage.getItem(
  'user'
);

const userData = storedUser
  ? JSON.parse(storedUser)
  : null;

console.log(userData);
```

# 🗁 AsyncStorage Helper Functions

Create reusable storage functions.

`src/storage/asyncStorage.ts`

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

export async function saveData<T>(
  key: string,
  value: T
): Promise<void> {
  await AsyncStorage.setItem(
    key,
    JSON.stringify(value)
  );
}

export async function getData<T>(
  key: string
): Promise<T | null> {
  const value = await AsyncStorage.getItem(key);

  if (value === null) {
    return null;
  }

  return JSON.parse(value) as T;
}

export async function removeData(
  key: string
): Promise<void> {
  await AsyncStorage.removeItem(key);
}

export async function clearStorage(): Promise<void> {
  await AsyncStorage.clear();
}
```

Usage:

```tsx
import {
  saveData,
  getData,
  removeData
} from './storage/asyncStorage';

await saveData('theme', {
  mode: 'dark'
});

const theme = await getData<{
  mode: string
}>('theme');

await removeData('theme');
```

For production applications, handle JSON parsing failures and storage exceptions explicitly.

# 🗁 AsyncStorage Multiple Operations

AsyncStorage supports batch operations.

**Multi-set**

```tsx
await AsyncStorage.multiSet([
  ['username', 'Muhammad'],
  ['language', 'en'],
  ['theme', 'dark']
]);
```

**Multi-get**

```tsx
const values = await AsyncStorage.multiGet([
  'username',
  'language',
  'theme'
]);

console.log(values);
```

**Multi-remove**

```tsx
await AsyncStorage.multiRemove([
  'username',
  'language'
]);
```

Batch operations are useful when working with multiple related key-value entries.

# 🗁 AsyncStorage Best Practices

* Store only non-sensitive information.
* Use meaningful and consistent keys.
* Serialize objects carefully.
* Handle storage errors.
* Avoid unnecessarily large values.
* Use batch operations when appropriate.
* Avoid storing duplicate application state.
* Version persisted data when its structure changes.
* Avoid frequent writes for rapidly changing state.

AsyncStorage is not encrypted by default and should not be used as a secure credential vault.

# 🗁 MMKV Storage

MMKV is a high-performance key-value storage library based on Tencent's MMKV storage engine.

It is designed for fast persistent storage and provides synchronous APIs.

Common use cases:

* Application preferences.
* Persisted state.
* Small configuration values.
* Frequently accessed key-value data.

Install:

```bash
npm install react-native-mmkv
```

Follow the library's installation instructions for the React Native architecture and version being used.

# 🗁 MMKV Basic Operations

Example using the current MMKV API:

```tsx
import {
  createMMKV
} from 'react-native-mmkv';

const storage = createMMKV();

storage.set('username', 'Muhammad');

const username = storage.getString('username');

console.log(username);

storage.remove('username');
```

Supported value types include:

* Strings.
* Numbers.
* Booleans.
* Binary data through supported APIs.

# 🗁 MMKV JSON Storage

Objects can be stored as serialized JSON.

```tsx
const user = {
  id: 1,
  name: 'Muhammad'
};

storage.set(
  'user',
  JSON.stringify(user)
);

const storedUser = storage.getString('user');

const userData = storedUser
  ? JSON.parse(storedUser)
  : null;
```

# 🗁 AsyncStorage vs MMKV

| Feature | AsyncStorage | MMKV |
|---|---|---|
| Storage model | Key-value | Key-value |
| API | Asynchronous | Synchronous |
| Performance | Suitable for general persistence | Optimized for fast access |
| JSON handling | Manual serialization | Manual serialization |
| Encryption | Not encrypted by default | Encryption options available |
| Typical use | Preferences and simple persistence | High-performance application state |

Choose storage based on actual application requirements and library compatibility.

# 🗁 Secure Storage

Sensitive information should be stored using platform-protected storage mechanisms.

Examples include:

* Access tokens.
* Refresh tokens.
* Authentication credentials.
* Encryption keys.
* Sensitive user preferences.

Platform security mechanisms:

| Platform | Secure Storage Mechanism |
|---|---|
| iOS | Keychain |
| Android | Android Keystore-backed encryption |
| Expo | SecureStore |

# 🗁 Expo SecureStore

Expo SecureStore provides encrypted key-value storage using platform-specific secure storage facilities.

Install:

```bash
npx expo install expo-secure-store
```

**Save a value**

```tsx
import * as SecureStore from 'expo-secure-store';

await SecureStore.setItemAsync(
  'accessToken',
  'example-access-token'
);
```

**Retrieve a value**

```tsx
const token = await SecureStore.getItemAsync(
  'accessToken'
);

console.log(token);
```

**Delete a value**

```tsx
await SecureStore.deleteItemAsync(
  'accessToken'
);
```

# 🗁 SecureStore with JSON

SecureStore stores string values, so structured objects must be serialized.

```tsx
import * as SecureStore from 'expo-secure-store';

interface Credentials {
  accessToken: string;
  refreshToken: string;
}

async function saveCredentials(
  credentials: Credentials
) {
  await SecureStore.setItemAsync(
    'credentials',
    JSON.stringify(credentials)
  );
}

async function getCredentials(): Promise<Credentials | null> {
  const value = await SecureStore.getItemAsync(
    'credentials'
  );

  return value
    ? JSON.parse(value) as Credentials
    : null;
}
```

Validate parsed data and handle storage errors before using credentials.

# 🗁 Secure Storage Limitations

Secure storage is designed for relatively small sensitive values rather than large application datasets.

Considerations:

* Storage capacity varies by platform.
* Biometric access configuration may affect availability.
* Android backup behavior requires appropriate configuration.
* iOS Keychain persistence can differ from ordinary application file storage.
* Secure storage does not replace server-side authentication.
* Encryption key management remains important.

# 🗁 File System Storage

File storage allows applications to save and retrieve files on the device.

Common file types:

* Images.
* Videos.
* Audio recordings.
* PDF documents.
* Exported reports.
* Downloaded files.
* Application-generated documents.

File storage is appropriate when data is naturally represented as a file rather than a database record.

# 🗁 Expo FileSystem

Expo FileSystem provides APIs for accessing the application's file system.

Install:

```bash
npx expo install expo-file-system
```

Modern Expo FileSystem APIs include:

* `File`
* `Directory`
* `Paths`

These APIs provide object-oriented file and directory operations.

# 🗁 Creating a File

Example:

```tsx
import {
  File,
  Paths
} from 'expo-file-system';

const file = new File(
  Paths.document,
  'notes.txt'
);

file.create({
  intermediates: true,
  overwrite: true
});

file.write('Hello React Native');
```

The document directory is commonly used for application documents that should persist across application launches.

# 🗁 Reading a File

```tsx
import {
  File,
  Paths
} from 'expo-file-system';

const file = new File(
  Paths.document,
  'notes.txt'
);

if (file.exists) {
  const content = await file.text();

  console.log(content);
}
```

# 🗁 Updating a File

```tsx
const file = new File(
  Paths.document,
  'notes.txt'
);

file.write('Updated note content');
```

# 🗁 Deleting a File

```tsx
const file = new File(
  Paths.document,
  'notes.txt'
);

if (file.exists) {
  file.delete();
}
```

# 🗁 Creating Directories

```tsx
import {
  Directory,
  Paths
} from 'expo-file-system';

const documentsDirectory = new Directory(
  Paths.document,
  'my-documents'
);

documentsDirectory.create({
  intermediates: true,
  idempotent: true
});
```

Directories help organize application files.

# 🗁 File Downloading

Expo FileSystem supports downloading remote files.

```tsx
import {
  File,
  Paths
} from 'expo-file-system';

async function downloadDocument(url: string) {
  const destination = new File(
    Paths.document,
    'document.pdf'
  );

  const downloadedFile = await File.downloadFileAsync(
    url,
    destination
  );

  return downloadedFile.uri;
}
```

Consider file size, network failures, available storage, and access permissions when downloading large files.

# 🗁 File Uploading

Files can be uploaded using Fetch, Axios, or another HTTP client.

Example:

```tsx
async function uploadImage(uri: string) {
  const formData = new FormData();

  formData.append('image', {
    uri,
    name: 'image.jpg',
    type: 'image/jpeg'
  } as any);

  const response = await fetch(
    'https://api.example.com/upload',
    {
      method: 'POST',
      body: formData
    }
  );

  if (!response.ok) {
    throw new Error('Upload failed');
  }

  return response.json();
}
```

The selected file's actual MIME type and filename should be used rather than assuming every file is JPEG.

# 🗁 Storage Directories

Mobile operating systems provide different storage locations.

Common concepts:

| Directory | Purpose |
|---|---|
| Document directory | Persistent application documents |
| Cache directory | Temporary and recreatable files |
| Application support directory | Internal application support data |
| Temporary directory | Short-lived temporary files |
| External storage | Platform-dependent shared storage |

The exact directories and access restrictions vary between Android and iOS.

# 🗁 SQLite Database

SQLite is a lightweight relational database engine commonly used for mobile applications.

It stores structured data in a local database file.

Common use cases:

* Offline applications.
* Transaction records.
* User profiles.
* Product catalogs.
* Inventory records.
* Local search.
* Structured caching.
* Data synchronization.

SQLite supports:

* Tables.
* Columns.
* Primary keys.
* Foreign keys.
* Indexes.
* SQL queries.
* Transactions.
* Constraints.

# 🗁 SQLite Installation

Expo applications can use Expo SQLite.

Install:

```bash
npx expo install expo-sqlite
```

Expo SQLite provides a persistent SQLite database for React Native applications.

# 🗁 Opening a SQLite Database

```tsx
import * as SQLite from 'expo-sqlite';

const db = await SQLite.openDatabaseAsync(
  'app.db'
);
```

The database is stored in the application's persistent storage.

# 🗁 Creating SQLite Tables

```tsx
await db.execAsync(`
  CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE
  );
`);
```

This creates a table named `users` if it does not already exist.

# 🗁 Inserting SQLite Records

Use parameterized queries to safely insert values.

```tsx
const result = await db.runAsync(
  'INSERT INTO users (name, email) VALUES (?, ?)',
  'Muhammad',
  'user@example.com'
);

console.log(result.lastInsertRowId);
```

Parameterized queries help prevent SQL injection.

# 🗁 Reading SQLite Records

```tsx
const users = await db.getAllAsync(
  'SELECT * FROM users'
);

console.log(users);
```

Retrieve a single record:

```tsx
const user = await db.getFirstAsync(
  'SELECT * FROM users WHERE id = ?',
  1
);

console.log(user);
```

# 🗁 Updating SQLite Records

```tsx
await db.runAsync(
  'UPDATE users SET name = ? WHERE id = ?',
  'Updated User',
  1
);
```

# 🗁 Deleting SQLite Records

```tsx
await db.runAsync(
  'DELETE FROM users WHERE id = ?',
  1
);
```

# 🗁 SQLite Transactions

Transactions group multiple database operations into a single logical operation.

A transaction can ensure that related changes are committed together or rolled back when an operation fails.

Example:

```tsx
await db.withTransactionAsync(async () => {
  await db.runAsync(
    'INSERT INTO users (name, email) VALUES (?, ?)',
    'User One',
    'one@example.com'
  );

  await db.runAsync(
    'INSERT INTO users (name, email) VALUES (?, ?)',
    'User Two',
    'two@example.com'
  );
});
```

Transactions are especially useful for operations involving multiple related records.

# 🗁 SQLite Indexes

Indexes improve query performance when searching or sorting large tables.

Example:

```sql
CREATE INDEX IF NOT EXISTS idx_users_email
ON users(email);
```

Indexes consume additional storage and increase the cost of certain write operations.

Create indexes based on actual query patterns.

# 🗁 SQLite Relationships

Relational databases support relationships between tables.

Example:

```sql
CREATE TABLE IF NOT EXISTS posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  title TEXT NOT NULL,
  content TEXT,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

A user can have multiple posts.

Query related data:

```sql
SELECT
  users.name,
  posts.title
FROM users
INNER JOIN posts
ON users.id = posts.user_id;
```

SQLite foreign key enforcement should be enabled and verified where required by the application.

# 🗁 SQLite Migrations

Database migrations manage schema changes over time.

Examples:

* Adding a column.
* Creating a table.
* Adding an index.
* Changing constraints.
* Migrating existing records.

A basic migration strategy uses a schema version.

```tsx
await db.execAsync(`
  CREATE TABLE IF NOT EXISTS migrations (
    version INTEGER PRIMARY KEY
  );
`);
```

Applications should check the existing database version before applying new migrations.

Do not assume that changing the table creation SQL automatically updates databases already installed on users' devices.

# 🗁 Realm Database

Realm is an object-oriented database commonly used in mobile applications.

It provides object-based persistence rather than requiring developers to interact with raw SQL for every operation.

Common features include:

* Object models.
* Persistent storage.
* Object queries.
* Relationships.
* Data observation.
* Local database operations.

Realm's product ecosystem and package APIs have evolved. Select the appropriate maintained package and verify its current React Native compatibility before introducing it into a project.

# 🗁 SQLite vs Realm

| Feature | SQLite | Realm |
|---|---|---|
| Data model | Relational | Object-oriented |
| Query approach | SQL | Object queries |
| Relationships | Foreign keys and joins | Object relationships |
| Schema | Tables and columns | Object models |
| Transactions | Supported | Supported |
| Typical use | Relational data | Object-centric mobile data |

Choose based on the application's data model, query complexity, ecosystem requirements, and maintenance needs.

# 🗁 WatermelonDB

WatermelonDB is a database solution designed for high-performance React and React Native applications, particularly those requiring large local datasets and offline synchronization workflows.

Features include:

* Lazy loading.
* Observable queries.
* Database-backed models.
* Structured persistence.
* Offline-first application support.

It is useful when applications need to manage larger local datasets without loading everything into JavaScript memory.

# 🗁 Storage with Redux Persist

Redux Persist allows Redux application state to be persisted and rehydrated across application launches.

Install:

```bash
npm install redux-persist
```

A storage engine such as AsyncStorage can be used for persistence.

Example:

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

import {
  persistReducer,
  persistStore
} from 'redux-persist';

const persistConfig = {
  key: 'root',
  storage: AsyncStorage
};
```

The persisted reducer is then connected to the Redux store.

Avoid persisting every part of application state automatically. Temporary UI state and sensitive information should be handled separately.

# 🗁 Storage with Zustand

Zustand provides a lightweight state management system with persistence middleware.

Install:

```bash
npm install zustand
```

Example:

```tsx
import {
  create
} from 'zustand';

import {
  createJSONStorage,
  persist
} from 'zustand/middleware';

import AsyncStorage from '@react-native-async-storage/async-storage';

interface SettingsState {
  theme: string;
  setTheme: (theme: string) => void;
}

export const useSettingsStore = create<SettingsState>()(
  persist(
    set => ({
      theme: 'light',

      setTheme: theme => set({
        theme
      })
    }),
    {
      name: 'settings-storage',

      storage: createJSONStorage(
        () => AsyncStorage
      )
    }
  )
);
```

The persistence middleware automatically saves and restores the selected state.

# 🗁 Storage with TanStack Query

TanStack Query primarily manages server state in memory.

Its persistence integration can preserve query cache data across application restarts.

Common benefits:

* Reduced repeated requests.
* Faster application startup.
* Improved offline experience.
* Persistent server-state cache.

Persistent caching should use appropriate expiration and invalidation strategies.

Do not treat cached API data as permanently authoritative.

# 🗁 Offline-First Storage Architecture

Offline-first applications use local storage as an important part of the application architecture.

Instead of requiring every screen to communicate directly with a remote API, the application can read local data and synchronize changes with the backend.

```mermaid
flowchart TD
    A["React Native UI"] --> B["Repository Layer"]
    B --> C["Local Database"]
    B --> D["Remote API"]
    C --> E["Cached Application Data"]
    D --> F["Backend Database"]
    G["Network Connectivity"] --> H["Sync Manager"]
    H --> C
    H --> D
    I["User Changes"] --> J["Pending Operations Queue"]
    J --> H
```

Important components:

* Local database.
* Repository layer.
* Synchronization manager.
* Pending operations queue.
* Conflict resolution.
* Network connectivity monitoring.

# 🗁 Data Synchronization

Data synchronization keeps local and remote information consistent.

Common synchronization strategies:

**Pull synchronization**

Retrieve updates from the server.

**Push synchronization**

Send local changes to the server.

**Bidirectional synchronization**

Exchange local and remote changes.

**Conflict resolution**

Resolve situations where the same record has been changed in multiple places.

Example synchronization flow:

```mermaid
sequenceDiagram
    participant App as React Native App
    participant DB as Local Database
    participant Sync as Sync Manager
    participant API as Backend API

    App->>DB: Read Local Data
    App->>DB: Save User Changes
    DB->>Sync: Pending Changes
    Sync->>API: Upload Changes
    API-->>Sync: Confirm Changes
    Sync->>API: Request Remote Updates
    API-->>Sync: Updated Records
    Sync->>DB: Update Local Database
    DB-->>App: Refreshed Data
```

A production synchronization system should also handle retries, duplicate operations, ordering, conflict resolution, and partial failures.

# 🗁 Data Versioning

Stored data structures can change as an application evolves.

For example, an earlier application version may store:

```json
{
  "name": "Muhammad"
}
```

A newer version may require:

```json
{
  "name": "Muhammad",
  "language": "en"
}
```

Versioning helps applications migrate old data into the latest structure.

Possible strategies:

* Database schema versions.
* Migration functions.
* Versioned storage keys.
* Backward-compatible data parsing.
* Controlled cache invalidation.

# 🗁 Storage Security

Storage security is important because mobile devices may contain personal and business information.

Best practices:

* Store credentials in platform-protected secure storage.
* Avoid saving passwords in plaintext.
* Do not store sensitive information in AsyncStorage.
* Encrypt sensitive files where necessary.
* Validate data loaded from storage.
* Restrict access to private application directories.
* Remove sensitive information during logout.
* Avoid exposing sensitive data in logs.
* Apply database access controls where appropriate.
* Protect backups containing sensitive application data.
* Consider device compromise and rooted or jailbroken environments.

Secure storage reduces exposure but does not eliminate every risk associated with a compromised device.

# 🗁 Storage Performance

Storage operations can affect application responsiveness.

Performance considerations:

**Avoid excessive reads**

Cache frequently accessed values in application memory when appropriate.

**Use batch operations**

Group related key-value operations.

**Use database indexes**

Optimize frequently executed queries.

**Avoid blocking the JavaScript thread**

Use appropriate asynchronous APIs and native database capabilities.

**Manage large files efficiently**

Avoid loading unnecessarily large files entirely into memory.

**Limit unnecessary persistence**

Persist only data that needs to survive application restarts.

**Monitor database size**

Remove obsolete cached records and temporary files.

# 🗁 Storage Lifecycle

Mobile applications should manage stored information throughout the application lifecycle.

Important events:

* Application installation.
* First launch.
* User login.
* Application upgrade.
* User logout.
* Cache expiration.
* Database migration.
* Application uninstallation.

Example lifecycle:

```mermaid
flowchart TD
    A["Application Installation"] --> B["Initialize Storage"]
    B --> C["First Launch"]
    C --> D["Save Preferences"]
    D --> E["User Authentication"]
    E --> F["Persist Application Data"]
    F --> G["Application Upgrade"]
    G --> H["Run Migrations"]
    H --> I["Continue Application"]
    I --> J["User Logout"]
    J --> K["Remove Sensitive Data"]
```

Application uninstallation generally removes private application storage, although platform backup and synchronization behavior can affect whether some information survives.

# 🗁 Common Storage Problems

**Data disappears after restarting the application**

Possible causes:

* Data was stored only in React state.
* Persistent storage was not used.
* Data was not written successfully.
* Storage errors were ignored.

**JSON parsing error**

Possible causes:

* Invalid stored JSON.
* Incompatible data structure.
* Partial or corrupted storage value.
* Incorrect serialization.

**Secure storage value is unavailable**

Possible causes:

* Incorrect key.
* Application reinstall.
* Platform keychain or keystore behavior.
* Biometric or device security configuration.
* Storage operation failure.

**SQLite query fails**

Possible causes:

* Incorrect SQL syntax.
* Missing table.
* Incorrect column name.
* Database migration not applied.
* Constraint violation.

**Large storage consumption**

Possible causes:

* Unmanaged cache files.
* Duplicate downloads.
* Excessive image storage.
* Unused database records.
* Missing cleanup routines.

**Data synchronization conflicts**

Possible causes:

* Concurrent updates.
* Offline changes.
* Duplicate synchronization.
* Missing version checks.
* Inadequate conflict resolution.

# 🗁 Choosing the Right Storage Solution

| Requirement | Recommended Approach |
|---|---|
| Theme preference | AsyncStorage or MMKV |
| Language preference | AsyncStorage or MMKV |
| Small non-sensitive settings | AsyncStorage or MMKV |
| Frequently accessed key-value state | MMKV |
| Access and refresh tokens | SecureStore or native secure storage |
| Images and documents | FileSystem |
| Structured relational data | SQLite |
| Large offline datasets | SQLite or an appropriate object database |
| Persistent Redux state | Redux Persist |
| Persistent Zustand state | Zustand Persist |
| Server-state caching | TanStack Query |
| Offline-first architecture | Local database plus synchronization |

No single storage mechanism is ideal for every type of application data.

# 🗁 Practical Exercises

**Exercise 1: Persistent Theme Settings**

Build an application with light and dark themes.

Requirements:

* Save the selected theme.
* Restore the theme after restarting.
* Update the interface immediately.
* Handle missing preferences.

**Exercise 2: User Preferences**

Create a settings screen.

Requirements:

* Save language preference.
* Save notification preference.
* Save user display settings.
* Restore settings on application startup.

**Exercise 3: Secure Authentication Storage**

Build a login persistence workflow.

Requirements:

* Save authentication credentials securely.
* Retrieve credentials during application startup.
* Implement logout.
* Remove sensitive information after logout.

**Exercise 4: File Manager**

Build a simple document manager.

Requirements:

* Create files.
* Read file contents.
* Rename files.
* Delete files.
* Organize files into directories.

**Exercise 5: SQLite CRUD Application**

Create a local contact management application.

Requirements:

* Create a contacts table.
* Insert contacts.
* Retrieve contacts.
* Update contacts.
* Delete contacts.
* Search contacts.

**Exercise 6: Offline Notes Application**

Build an offline-first notes application.

Requirements:

* Store notes locally.
* Edit and delete notes.
* Persist changes.
* Display notes without internet access.
* Synchronize changes with a backend when connectivity returns.

**Exercise 7: Database Migration**

Create a database migration workflow.

Requirements:

* Create an initial schema.
* Add a new column.
* Migrate existing records.
* Maintain backward compatibility where required.
* Handle migration failures.

**Exercise 8: Persistent State Management**

Build a Zustand or Redux application with persistent state.

Requirements:

* Save selected application state.
* Restore state on startup.
* Exclude temporary UI state.
* Handle persisted-state version changes.

# 🗁 Official Documentation and Resources

* [React Native AsyncStorage](https://react-native-async-storage.github.io/async-storage/)
* [React Native MMKV](https://github.com/mrousavy/react-native-mmkv)
* [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
* [Expo FileSystem](https://docs.expo.dev/versions/latest/sdk/filesystem/)
* [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/)
* [SQLite Documentation](https://www.sqlite.org/docs.html)
* [Realm Documentation](https://www.mongodb.com/docs/atlas/device-sdks/)
* [WatermelonDB Documentation](https://watermelondb.dev/)
* [Redux Persist](https://github.com/rt2zz/redux-persist)
* [Zustand Documentation](https://zustand.docs.pmnd.rs/)
* [TanStack Query Documentation](https://tanstack.com/query/latest/docs/framework/react/overview)
* [Apple Keychain Services](https://developer.apple.com/documentation/security/keychain_services)
* [Android Keystore System](https://developer.android.com/privacy-and-security/keystore)

# 🗁 Key Takeaways

* React Native applications use multiple storage mechanisms depending on data requirements.
* In-memory storage is temporary and does not automatically survive application termination.
* AsyncStorage provides persistent, unencrypted key-value storage.
* MMKV provides high-performance key-value persistence.
* SecureStore uses platform-specific protected storage mechanisms.
* FileSystem APIs manage documents, images, downloads, and other files.
* SQLite provides structured relational database storage.
* Realm and WatermelonDB provide alternative object-oriented and offline-focused database approaches.
* Redux Persist and Zustand Persist support application state persistence.
* TanStack Query can persist server-state caches.
* Offline-first applications combine local storage with remote synchronization.
* Database migrations are essential when application schemas evolve.
* Sensitive credentials require appropriate secure storage.
* Storage performance, lifecycle management, and data integrity are important production concerns.
