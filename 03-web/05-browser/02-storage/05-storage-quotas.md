# Storage Quotas

Browser storage quotas define how much data a website can store on a user's device.

Browsers provide different storage mechanisms, including:

* Local Storage.
* Session Storage.
* IndexedDB.
* Cache Storage.
* Cookies.
* Other browser-managed storage systems.

Each storage mechanism has its own limits, policies, and behavior.

Storage quotas are important because web applications increasingly store data locally for offline functionality, caching, synchronization, and improved performance.

Understanding storage quotas helps developers prevent storage failures and build reliable browser-based applications.

# 🗁 What Is a Storage Quota?

A storage quota is the maximum amount of storage that a browser allows a website or origin to consume under its storage policies.

For example, an application may store:

* User-generated documents.
* Cached API responses.
* Product catalogs.
* Images and media files.
* Offline application data.
* Database records.

When an application exceeds its available storage capacity, additional storage operations may fail.

The browser determines available storage based on factors such as:

* Available disk space.
* Browser implementation.
* Origin storage usage.
* Storage type.
* Device conditions.
* Browser eviction policies.

There is no single universal storage limit that applies to every browser.

# 🗁 Origin-Based Storage

Most browser-managed website storage is associated with an origin or storage key.

An origin consists of:

* Scheme.
* Hostname.
* Port.

Example:

```text
https://example.com:443
```

Different origins generally have separate storage areas.

For example:

```text
https://example.com
https://app.example.com
http://example.com
```

These are separate origins and do not normally share their origin-scoped storage.

Modern browser storage partitioning may also consider additional context, such as the top-level site.

# 🗁 Storage Types and Quotas

Different storage mechanisms have different storage characteristics.

| Storage Type | Data Format | Typical Use |
| --- | --- | --- |
| Cookies | Name-value pairs | Sessions and request state |
| Local Storage | Strings | Persistent preferences |
| Session Storage | Strings | Temporary page state |
| IndexedDB | Structured data | Large client-side datasets |
| Cache Storage | Request and Response objects | Offline resources |

Local Storage and Session Storage commonly have relatively small limits, while IndexedDB and Cache Storage can support substantially larger datasets.

Actual limits depend on browser policies and available resources.

# 🗁 Persistent and Best-Effort Storage

The Storage Standard distinguishes between storage persistence behaviors.

**Best-Effort Storage**

Best-effort storage is the default behavior for most website storage.

The browser may remove stored data under storage pressure or according to its eviction policies.

Examples include:

* IndexedDB records.
* Cache Storage entries.
* Other origin-managed storage.

**Persistent Storage**

Persistent storage is storage that receives stronger protection against automatic browser eviction.

Web applications can request persistent storage using the Storage API.

Example:

```javascript
async function requestPersistence() {
  const granted = await navigator.storage.persist();

  console.log("Persistent storage granted:", granted);
}

requestPersistence();
```

The browser decides whether to grant the request.

Persistent storage is not a guarantee against user-initiated deletion, private browsing cleanup, or other browser-specific data removal.

# 🗁 Checking Storage Usage

The Storage API provides `navigator.storage.estimate()` to retrieve approximate storage usage and quota information.

Example:

```javascript
async function checkStorage() {
  const estimate = await navigator.storage.estimate();

  console.log("Storage usage:", estimate.usage);

  console.log("Storage quota:", estimate.quota);
}

checkStorage();
```

The returned object commonly contains:

| Property | Description |
| --- | --- |
| `usage` | Estimated storage currently used |
| `quota` | Estimated storage capacity available to the origin |

Both values are expressed in bytes.

These values are estimates rather than guaranteed exact measurements.

# 🗁 Calculating Storage Usage

Storage estimates can be converted into more readable units.

Example:

```javascript
async function displayStorageUsage() {
  const { usage = 0, quota = 0 } =
    await navigator.storage.estimate();

  const usedMB = usage / (1024 * 1024);

  const quotaMB = quota / (1024 * 1024);

  const percentage = quota > 0
    ? (usage / quota) * 100
    : 0;

  console.log(`Used: ${usedMB.toFixed(2)} MB`);

  console.log(`Quota: ${quotaMB.toFixed(2)} MB`);

  console.log(`Usage: ${percentage.toFixed(2)}%`);
}

displayStorageUsage();
```

This is useful for monitoring application storage consumption.

# 🗁 Requesting Persistent Storage

Use `navigator.storage.persist()` to request persistent storage for an origin.

Example:

```javascript
async function enablePersistentStorage() {
  if (!navigator.storage?.persist) {
    console.log("Persistent storage is unavailable");

    return;
  }

  const granted = await navigator.storage.persist();

  if (granted) {
    console.log("Persistent storage granted");
  } else {
    console.log("Persistent storage was not granted");
  }
}

enablePersistentStorage();
```

The browser may evaluate factors such as:

* User engagement.
* Application usage.
* Browser policies.
* Storage conditions.

Applications should not assume that every request will be approved.

# 🗁 Checking Persistent Storage Status

Use `navigator.storage.persisted()` to determine whether persistent storage has already been granted.

Example:

```javascript
async function checkPersistence() {
  if (!navigator.storage?.persisted) {
    console.log("Persistence status is unavailable");

    return;
  }

  const isPersistent = await navigator.storage.persisted();

  console.log("Persistent storage:", isPersistent);
}

checkPersistence();
```

The method returns a Promise that resolves to a boolean.

# 🗁 Storage Quota Exceeded

A storage operation may fail when the application exceeds its available storage capacity.

For example, IndexedDB operations may produce a `QuotaExceededError`.

Example:

```javascript
try {
  localStorage.setItem("largeData", "some large data");
} catch (error) {
  if (error.name === "QuotaExceededError") {
    console.error("Storage quota exceeded");
  } else {
    console.error("Storage operation failed:", error);
  }
}
```

Different storage APIs report storage failures through their own error-handling mechanisms.

Developers should handle these errors rather than assuming that storage operations always succeed.

# 🗁 Handling IndexedDB Quota Errors

IndexedDB provides request and transaction error events.

Example:

```javascript
const transaction = database.transaction(
  "documents",
  "readwrite"
);

const store = transaction.objectStore("documents");

store.add({
  id: 1,
  title: "Project Documentation"
});

transaction.onerror = (event) => {
  const error = event.target.error;

  if (error?.name === "QuotaExceededError") {
    console.error("IndexedDB quota exceeded");
  } else {
    console.error("Transaction failed:", error);
  }
};
```

Applications should also handle transaction aborts and provide appropriate recovery behavior.

# 🗁 Storage Eviction

Storage eviction occurs when a browser removes stored website data.

A browser may evict best-effort storage when it needs to reclaim disk space.

Possible consequences include:

* Lost offline data.
* Missing cached resources.
* Removed IndexedDB records.
* Application state resets.
* Additional network requests.

Eviction policies vary between browsers.

An application should be designed to recover gracefully when locally stored data disappears.

For example, an application can retrieve fresh data from its server when a local database is empty.

# 🗁 Handling Storage Eviction

A reliable application should not depend entirely on locally stored data.

A common recovery strategy:

* Check whether local data exists.
* Attempt to load cached records.
* Retrieve missing data from the server.
* Store the retrieved data locally.
* Continue using local data when offline.
* Synchronize changes when connectivity returns.

Example:

```javascript
async function loadProducts() {
  const cachedProducts = await getProductsFromDatabase();

  if (cachedProducts.length > 0) {
    return cachedProducts;
  }

  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to load products");
  }

  const products = await response.json();

  await saveProductsToDatabase(products);

  return products;
}
```

This example assumes that `getProductsFromDatabase()` and `saveProductsToDatabase()` are application-defined IndexedDB functions.

# 🗁 Checking Storage Persistence and Usage Together

A storage monitoring function can inspect usage and persistence status.

Example:

```javascript
async function inspectStorage() {
  if (!navigator.storage) {
    throw new Error("Storage API is unavailable");
  }

  const estimate = await navigator.storage.estimate();

  const persistent = await navigator.storage.persisted();

  const usage = estimate.usage ?? 0;

  const quota = estimate.quota ?? 0;

  console.log({
    usage,
    quota,
    usagePercentage: quota
      ? (usage / quota) * 100
      : 0,
    persistent
  });
}

inspectStorage();
```

This provides useful information for application diagnostics.

# 🗁 Clearing Website Storage

Users and developers can remove website storage through browser settings or Developer Tools.

In Chrome:

* Open Developer Tools.
* Select the Application panel.
* Open Storage.
* Inspect the storage categories.
* Select the data you want to remove.
* Use the available clear-storage controls.

Depending on browser support, clearing site data may remove:

* Cookies.
* Local Storage.
* Session Storage.
* IndexedDB.
* Cache Storage.
* Service Worker registrations.
* Other website-managed storage.

Clearing storage can help test first-time application behavior and recover from corrupted client-side state.

# 🗁 Browser Storage Debugging

Browser Developer Tools provides storage inspection features.

The Application panel can help developers:

* Inspect stored data.
* Identify large storage consumers.
* Remove obsolete entries.
* Inspect IndexedDB databases.
* Examine Cache Storage.
* Review cookies.
* Clear website data.

For programmatic inspection, use:

```javascript
const estimate = await navigator.storage.estimate();

console.table({
  usage: estimate.usage,
  quota: estimate.quota
});
```

For more detailed storage diagnostics, browser-specific tools may provide additional information.

# 🗁 Best Practices

* Monitor storage usage in applications that store substantial data.
* Use `navigator.storage.estimate()` for storage diagnostics.
* Request persistent storage when justified by application requirements.
* Handle `QuotaExceededError`.
* Avoid storing duplicate or unnecessary data.
* Remove obsolete cached resources.
* Design offline applications to recover from data loss.
* Do not assume storage quotas are identical across browsers.
* Do not assume persistent storage can never be deleted.
* Prefer IndexedDB for larger structured datasets.
* Provide synchronization and recovery mechanisms for important user data.
* Test storage behavior under constrained disk-space conditions.

# 🗁 Key Takeaways

* Browser storage quotas limit how much data websites can store.
* Storage limits vary between browsers and devices.
* Website storage is generally isolated by origin or storage partition.
* Best-effort storage may be removed under storage pressure.
* Persistent storage receives stronger protection against automatic eviction.
* `navigator.storage.estimate()` provides approximate usage and quota information.
* `navigator.storage.persist()` requests persistent storage.
* `navigator.storage.persisted()` checks persistence status.
* Storage operations can fail with `QuotaExceededError`.
* Reliable applications should handle storage failures and recover from data loss.
