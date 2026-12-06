# iOS Performance

iOS application performance directly affects user experience, responsiveness, battery consumption, and application stability.

A high-performance application should launch quickly, respond smoothly to user interactions, use memory efficiently, minimize unnecessary network activity, and avoid excessive battery consumption.

Performance optimization involves identifying bottlenecks, measuring actual behavior, and applying targeted improvements.

# 🗁 Performance Fundamentals

Application performance is influenced by several factors:

| Area | Performance Consideration |
|---|---|
| CPU | Efficient computation and background processing |
| Memory | Controlled allocation and object lifecycle |
| GPU | Efficient rendering and animation |
| Networking | Reduced latency and optimized data transfer |
| Storage | Efficient database and file operations |
| Battery | Reduced background activity and energy consumption |
| Application startup | Fast initialization and dependency loading |
| UI responsiveness | Smooth scrolling and interaction |

# 🗁 iOS Performance Architecture

A typical performance optimization workflow involves monitoring, profiling, identifying bottlenecks, and improving the affected components.

```mermaid
flowchart TD
    A[Application Performance] --> B[Measure Performance]
    B --> C[Identify Bottleneck]
    C --> D{Performance Area}
    D --> E[CPU Optimization]
    D --> F[Memory Optimization]
    D --> G[UI Rendering]
    D --> H[Network Optimization]
    D --> I[Storage Optimization]
    E --> J[Apply Improvements]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[Measure Again]
    K --> L{Target Achieved?}
    L -->|No| C
    L -->|Yes| M[Validate Improvements]
```

# 🗁 Measuring Performance

Performance optimization should begin with measurement rather than assumptions.

Apple provides several tools for measuring application performance.

| Tool | Purpose |
|---|---|
| Instruments | Profiles CPU, memory, network, and energy usage |
| Time Profiler | Identifies CPU-intensive functions |
| Allocations | Tracks memory allocations |
| Leaks | Detects memory leaks |
| Core Animation | Investigates rendering performance |
| Network | Analyzes network activity |
| Energy Log | Examines energy consumption |
| Xcode Organizer | Provides application performance and crash metrics |

# 🗁 Instruments

Instruments is Apple's performance profiling application included with Xcode.

Open Instruments:

1. Open the iOS project in Xcode.
2. Select Product.
3. Select Profile.
4. Choose an instrument.
5. Run the application.
6. Reproduce the performance issue.
7. Analyze the collected data.

Common profiling instruments:

<text weight="semibold">Time Profiler</text>

Identifies functions consuming significant CPU time.

<text weight="semibold">Allocations</text>

Tracks memory allocations and object lifetimes.

<text weight="semibold">Leaks</text>

Detects memory that remains allocated but is no longer reachable through the application's ownership graph.

<text weight="semibold">Core Animation</text>

Helps investigate rendering problems, animation performance, and frame-rate issues.

<text weight="semibold">Network</text>

Helps analyze network requests, connection behavior, and data transfer.

<text weight="semibold">Energy Log</text>

Provides insight into energy-intensive application activity.

# 🗁 CPU Optimization

The CPU executes application instructions and performs computations.

CPU-intensive operations can make the interface unresponsive when they run on the main thread.

Common causes include:

* Complex calculations.
* Large JSON parsing operations.
* Image processing.
* Excessive loops.
* Synchronous network requests.
* Repeated database queries.
* Unnecessary object creation.

# 🗁 Main Thread and Background Processing

The main thread is responsible for application interface updates and event handling.

Long-running operations should generally execute away from the main thread.

```mermaid
flowchart TD
    A[User Interaction] --> B[Main Thread]
    B --> C[Start Background Task]
    C --> D[Background Processing]
    D --> E[Return Result]
    E --> F[Update UI on Main Actor]
```

Example using Grand Central Dispatch:

```swift
DispatchQueue.global(qos: .userInitiated).async {

    let result = performHeavyCalculation()

    DispatchQueue.main.async {
        updateInterface(with: result)
    }
}
```

The `.userInitiated` quality-of-service level is appropriate for work needed to complete a user-requested operation.

Other quality-of-service levels include:

| QoS | Intended Use |
|---|---|
| `.userInteractive` | Immediate interactive work |
| `.userInitiated` | Work requested by the user |
| `.default` | General-purpose work |
| `.utility` | Longer-running work with visible progress |
| `.background` | Work that is not immediately visible to the user |

Choose the priority based on the actual importance of the operation.

# 🗁 Swift Concurrency

Swift concurrency provides structured ways to execute asynchronous operations.

Use `Task` and `async/await` to avoid blocking the main thread while waiting for asynchronous work.

```swift
func loadData() async throws -> [String] {
    let url = URL(string: "https://example.com/data.json")!

    let (data, _) = try await URLSession.shared.data(from: url)

    return try JSONDecoder().decode([String].self, from: data)
}
```

Example view model:

```swift
import SwiftUI

@MainActor
final class DataViewModel: ObservableObject {

    @Published private(set) var items: [String] = []
    @Published private(set) var errorMessage: String?

    func loadData() async {
        do {
            items = try await DataService().loadItems()
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}
```

The service should perform network operations asynchronously rather than blocking the interface.

# 🗁 Task Priority

Swift concurrency supports task priorities.

```swift
Task(priority: .userInitiated) {
    await loadImportantData()
}
```

Common priorities include:

* `.high`
* `.userInitiated`
* `.medium`
* `.low`
* `.utility`
* `.background`

Task priorities are scheduling hints. They do not guarantee execution order or immediate execution.

# 🗁 Memory Management

Memory management controls how application objects are allocated and released.

Poor memory management can cause:

* Excessive memory consumption.
* Application termination.
* Slow performance.
* Retain cycles.
* Memory leaks.
* Unnecessary object retention.

Swift uses Automatic Reference Counting (ARC) to manage the lifetime of class instances.

# 🗁 Automatic Reference Counting

ARC tracks strong references to class instances.

When an instance no longer has any strong references, ARC can deallocate it.

```swift
class User {
    let name: String

    init(name: String) {
        self.name = name
    }

    deinit {
        print("User deallocated")
    }
}

var user: User? = User(name: "Alex")

user = nil
```

When the optional variable is set to `nil`, the object can be deallocated if no other strong references exist.

# 🗁 Strong, Weak, and Unowned References

Swift provides three reference ownership patterns.

| Reference | Behavior |
|---|---|
| `strong` | Keeps an object alive |
| `weak` | Does not keep an object alive and becomes `nil` after deallocation |
| `unowned` | Does not keep an object alive and assumes the referenced object remains available |

Example:

```swift
class Department {
    let name: String
    weak var manager: Employee?

    init(name: String) {
        self.name = name
    }
}

class Employee {
    let name: String
    var department: Department?

    init(name: String) {
        self.name = name
    }
}
```

Weak references are useful for avoiding strong reference cycles when the referenced object may be deallocated independently.

# 🗁 Retain Cycles

A retain cycle occurs when objects strongly reference each other, preventing their deallocation.

```swift
class Parent {
    var child: Child?
}

class Child {
    var parent: Parent?
}
```

If both properties are strong references, the objects can keep each other alive.

Use a weak reference when the ownership relationship does not require both objects to retain each other.

```swift
class Parent {
    var child: Child?
}

class Child {
    weak var parent: Parent?
}
```

# 🗁 Closure Capture Lists

Closures can create retain cycles when they strongly capture `self`.

Problematic example:

```swift
class ViewModel {

    var completion: (() -> Void)?

    func setup() {
        completion = {
            self.performAction()
        }
    }

    func performAction() {
        print("Action completed")
    }
}
```

If the instance retains the closure and the closure strongly retains the instance, a retain cycle occurs.

Use a capture list:

```swift
func setup() {
    completion = { [weak self] in
        self?.performAction()
    }
}
```

Use `[unowned self]` only when the referenced object is guaranteed to remain alive for the closure's execution.

# 🗁 Memory Optimization

Recommended practices:

* Release unused objects promptly.
* Avoid unnecessary strong references.
* Use weak references where ownership requires them.
* Avoid retaining large objects in long-lived closures.
* Limit the number of cached images.
* Load large resources when needed.
* Use efficient data structures.
* Investigate memory growth with Instruments.
* Avoid unnecessarily copying large collections.

# 🗁 Copy-on-Write

Swift value types commonly use copy-on-write optimization.

Collections such as `Array`, `Dictionary`, and `Set` can share storage until one of the values is modified.

```swift
var firstArray = [1, 2, 3]

var secondArray = firstArray

secondArray.append(4)

print(firstArray)  // [1, 2, 3]
print(secondArray) // [1, 2, 3, 4]
```

This allows value semantics without requiring an immediate physical copy for every assignment.

# 🗁 Image Optimization

Images can consume significant memory, particularly when applications load many large images.

Consider an image with dimensions of 4000 × 3000 pixels.

An uncompressed 32-bit RGBA representation can require approximately:

\[
4000 \times 3000 \times 4 = 48,000,000
\]

That is approximately 48 MB of pixel data before additional overhead.

A compressed JPEG or HEIF file may be much smaller on disk, but decoding still requires memory for its pixel representation.

# 🗁 Image Loading Best Practices

* Use appropriately sized images.
* Avoid loading full-resolution images into small thumbnails.
* Decode images away from the main thread when appropriate.
* Cache frequently accessed images.
* Limit concurrent image downloads.
* Cancel image requests when no longer needed.
* Use modern image formats where appropriate.
* Avoid unnecessary image transformations.

# 🗁 Image Downsampling

Downsampling creates a smaller decoded image from a large source image.

This reduces memory consumption when displaying thumbnails.

```swift
import ImageIO
import UIKit

func downsampleImage(
    at url: URL,
    to pointSize: CGSize,
    scale: CGFloat
) -> UIImage? {

    let sourceOptions: [CFString: Any] = [
        kCGImageSourceShouldCache: false
    ]

    guard let source = CGImageSourceCreateWithURL(
        url as CFURL,
        sourceOptions as CFDictionary
    ) else {
        return nil
    }

    let maxDimension = max(
        pointSize.width,
        pointSize.height
    ) * scale

    let thumbnailOptions: [CFString: Any] = [
        kCGImageSourceCreateThumbnailFromImageAlways: true,
        kCGImageSourceThumbnailMaxPixelSize: maxDimension,
        kCGImageSourceShouldCacheImmediately: true
    ]

    guard let image = CGImageSourceCreateThumbnailAtIndex(
        source,
        0,
        thumbnailOptions as CFDictionary
    ) else {
        return nil
    }

    return UIImage(cgImage: image)
}
```

Import the ImageIO framework when using these APIs.

# 🗁 Image Caching

Caching avoids repeatedly downloading or decoding the same images.

`NSCache` provides an in-memory cache suitable for transient resources.

```swift
import UIKit

final class ImageCache {

    static let shared = ImageCache()

    private let cache = NSCache<NSString, UIImage>()

    private init() {
        cache.countLimit = 100
        cache.totalCostLimit = 50 * 1024 * 1024
    }

    func image(forKey key: String) -> UIImage? {
        cache.object(forKey: key as NSString)
    }

    func store(_ image: UIImage, forKey key: String) {
        let cost = image.cgImage.map {
            $0.bytesPerRow * $0.height
        } ?? 0

        cache.setObject(
            image,
            forKey: key as NSString,
            cost: cost
        )
    }
}
```

`NSCache` can automatically evict cached objects under memory pressure. It should not be treated as permanent storage.

# 🗁 UI Rendering Performance

Smooth user interfaces require efficient rendering and layout operations.

Poor rendering performance can cause:

* Dropped frames.
* Stuttering animations.
* Delayed scrolling.
* Slow transitions.
* Unresponsive interactions.

# 🗁 Main Thread Responsiveness

The main thread should remain available for interface updates and user interactions.

Avoid:

* Large synchronous database operations.
* Heavy JSON decoding.
* Complex image processing.
* Long-running loops.
* Blocking network calls.
* Excessive layout calculations.

Move suitable work to background tasks and return results to the main actor when updating UI state.

# 🗁 SwiftUI Performance

SwiftUI uses a declarative rendering model.

The framework updates affected portions of the interface when relevant state changes.

Performance problems can arise from:

* Unnecessary state changes.
* Expensive view computations.
* Large collections.
* Unstable view identity.
* Repeated formatting operations.
* Excessive layout complexity.

# 🗁 Optimizing SwiftUI Views

Keep view bodies focused and avoid expensive calculations inside frequently evaluated view code.

Less efficient example:

```swift
struct ProductListView: View {

    let products: [Product]

    var body: some View {
        List(products) { product in
            Text(
                products
                    .filter { $0.isAvailable }
                    .map(\.name)
                    .joined(separator: ", ")
            )
        }
    }
}
```

The same filtering and string construction is unnecessarily repeated for every row.

Improved example:

```swift
struct ProductListView: View {

    let products: [Product]

    private var availableProducts: [Product] {
        products.filter(\.isAvailable)
    }

    var body: some View {
        List(availableProducts) { product in
            Text(product.name)
        }
    }
}
```

For expensive transformations, calculate the result in a suitable model or service layer and update it when the source data changes.

# 🗁 Lazy Containers

SwiftUI provides lazy containers for large collections.

| Container | Purpose |
|---|---|
| `VStack` | Arranges views vertically |
| `HStack` | Arranges views horizontally |
| `LazyVStack` | Creates child views as needed during vertical scrolling |
| `LazyHStack` | Creates child views as needed during horizontal scrolling |
| `LazyVGrid` | Creates grid items as needed |
| `LazyHGrid` | Creates horizontal grid items as needed |

Example:

```swift
ScrollView {
    LazyVStack(alignment: .leading) {
        ForEach(products) { product in
            ProductRow(product: product)
        }
    }
}
```

Lazy containers are useful for large scrolling collections. For smaller collections, ordinary stacks may be simpler and more efficient.

# 🗁 List Identity

SwiftUI relies on stable identity to determine which views correspond to which data items.

Use stable identifiers:

```swift
struct Product: Identifiable {
    let id: UUID
    let name: String
}
```

Then:

```swift
ForEach(products) { product in
    Text(product.name)
}
```

Avoid generating a new identifier every time the view is recomputed.

Unstable identity can cause unnecessary view reconstruction and unexpected state behavior.

# 🗁 View Equatability

SwiftUI can avoid some unnecessary updates when views have stable inputs and are equatable.

```swift
struct ProductRow: View, Equatable {

    let name: String
    let price: Double

    static func == (
        lhs: ProductRow,
        rhs: ProductRow
    ) -> Bool {

        lhs.name == rhs.name &&
        lhs.price == rhs.price
    }

    var body: some View {
        VStack(alignment: .leading) {
            Text(name)
            Text(price, format: .currency(code: "USD"))
        }
    }
}
```

Use `.equatable()` when profiling demonstrates that avoiding unnecessary updates is beneficial.

Do not add equatability indiscriminately. SwiftUI already performs substantial update optimization.

# 🗁 UIKit Rendering Performance

UIKit performance depends on efficient view layout, drawing, and animation.

Recommended practices:

* Reuse table and collection view cells.
* Avoid expensive work in `cellForRowAt`.
* Prepare images before displaying them.
* Minimize unnecessary Auto Layout calculations.
* Avoid repeatedly rebuilding large view hierarchies.
* Keep animations efficient.
* Avoid unnecessary layer effects.

# 🗁 UITableView Cell Reuse

UITableView reuses cells to reduce allocation and rendering costs.

```swift
import UIKit

class ProductCell: UITableViewCell {

    static let identifier = "ProductCell"

    func configure(with product: Product) {
        textLabel?.text = product.name
        detailTextLabel?.text = product.description
    }
}
```

Register the cell:

```swift
tableView.register(
    ProductCell.self,
    forCellReuseIdentifier: ProductCell.identifier
)
```

Dequeue a reusable cell:

```swift
let cell = tableView.dequeueReusableCell(
    withIdentifier: ProductCell.identifier,
    for: indexPath
) as! ProductCell
```

Reuse prevents the application from creating a new cell for every visible row.

# 🗁 UICollectionView Cell Reuse

UICollectionView provides reusable cells for grid and custom collection layouts.

```swift
let cell = collectionView.dequeueReusableCell(
    withReuseIdentifier: "ProductCell",
    for: indexPath
)
```

Prepare reusable cells efficiently and reset any state that may have been left over from a previous item.

# 🗁 Animation Performance

Animations should be smooth and avoid unnecessary rendering work.

Core Animation performs much of its compositing work efficiently through the system's rendering infrastructure.

SwiftUI example:

```swift
@State private var isExpanded = false

var body: some View {
    VStack {
        Button("Toggle") {
            withAnimation(.easeInOut(duration: 0.3)) {
                isExpanded.toggle()
            }
        }

        if isExpanded {
            Text("Expanded content")
                .transition(.opacity)
        }
    }
}
```

Avoid performing expensive calculations inside frequently updated animation state.

# 🗁 Frame Rate and Refresh Rate

Modern iOS devices support different display refresh rates.

The available refresh rate depends on device hardware and system behavior.

A high-refresh-rate display can provide smoother animation, but the application must still avoid unnecessary work and missed frame deadlines.

Use Instruments and Core Animation profiling to investigate rendering bottlenecks.

# 🗁 Network Performance Optimization

Network performance affects loading times, responsiveness, and energy consumption.

Common network bottlenecks include:

* Too many requests.
* Large response payloads.
* Repeated downloads.
* Slow server responses.
* Unnecessary polling.
* Poor caching.
* Inefficient image delivery.

# 🗁 URLSession Optimization

`URLSession` provides networking APIs for iOS applications.

```swift
import Foundation

struct APIService {

    func fetchUsers() async throws -> [User] {
        let url = URL(
            string: "https://example.com/api/users"
        )!

        let (data, response) = try await URLSession.shared.data(
            from: url
        )

        guard
            let httpResponse = response as? HTTPURLResponse,
            (200...299).contains(httpResponse.statusCode)
        else {
            throw URLError(.badServerResponse)
        }

        return try JSONDecoder().decode(
            [User].self,
            from: data
        )
    }
}
```

Check HTTP status codes and decode only valid responses.

# 🗁 Request Caching

HTTP caching reduces repeated network transfers.

Configure a URL session:

```swift
let configuration = URLSessionConfiguration.default

configuration.requestCachePolicy = .useProtocolCachePolicy

configuration.urlCache = URLCache(
    memoryCapacity: 20 * 1024 * 1024,
    diskCapacity: 100 * 1024 * 1024,
    diskPath: "api-cache"
)

let session = URLSession(
    configuration: configuration
)
```

Caching behavior also depends on HTTP response headers and request cache policies.

Sensitive data should not be cached without an appropriate security and privacy design.

# 🗁 Request Batching

Batching combines multiple operations into fewer network requests.

Instead of requesting each item separately:

```text
GET /users/1
GET /users/2
GET /users/3
GET /users/4
```

A backend may support:

```text
POST /users/batch
```

The application can retrieve multiple records in one operation.

Batching can reduce connection overhead and request latency, but the API should be designed around actual application needs.

# 🗁 Pagination

Pagination prevents applications from downloading large datasets unnecessarily.

Example API requests:

```text
GET /products?page=1&limit=20
GET /products?page=2&limit=20
GET /products?page=3&limit=20
```

Load additional records as the user approaches the end of the list.

Pagination improves memory efficiency and reduces initial loading time.

# 🗁 Network Retry Strategy

Temporary network failures may require retrying requests.

Use controlled retry behavior:

* Retry transient failures.
* Respect server-provided retry information where applicable.
* Apply exponential backoff.
* Add jitter to reduce synchronized retries.
* Limit the number of retry attempts.
* Avoid retrying permanent client errors.
* Avoid repeating non-idempotent operations without an idempotency strategy.

Example exponential backoff calculation:

\[
delay = \min(maxDelay, baseDelay \times 2^{attempt})
\]

Jitter can be added to avoid many clients retrying simultaneously.

# 🗁 Storage Performance

Storage operations can become a bottleneck when applications read or write large amounts of data.

Important storage technologies include:

| Technology | Typical Use |
|---|---|
| UserDefaults | Small preference values |
| Keychain | Credentials and sensitive secrets |
| Core Data | Structured persistent object graphs |
| SwiftData | Swift-native persistence |
| SQLite | Relational database storage |
| FileManager | File and directory operations |
| CloudKit | Apple ecosystem cloud data synchronization |

Choose storage technology according to the data model and workload.

# 🗁 Database Optimization

Database performance depends on query complexity, indexing, data volume, and transaction behavior.

Recommended practices:

* Avoid fetching unnecessary records.
* Use appropriate predicates.
* Add indexes for frequently queried attributes when supported.
* Fetch data in batches.
* Avoid repeatedly opening and closing database resources unnecessarily.
* Perform expensive operations away from the main actor.
* Use transactions for related updates.
* Monitor migration performance.

# 🗁 Core Data Batch Fetching

Core Data supports fetching data in batches.

```swift
let request = NSFetchRequest<NSManagedObject>(
    entityName: "Product"
)

request.fetchBatchSize = 50

let products = try context.fetch(request)
```

Batch fetching can reduce memory pressure when dealing with large result sets.

It does not necessarily limit the total number of returned objects; it controls how results are materialized and accessed in batches.

# 🗁 SwiftData Performance

SwiftData provides a declarative persistence model for Swift applications.

Example:

```swift
import SwiftData

@Model
final class Product {
    var name: String
    var price: Double

    init(name: String, price: Double) {
        self.name = name
        self.price = price
    }
}
```

Fetch records:

```swift
@Query(sort: \Product.name)
private var products: [Product]
```

For large datasets, use appropriate filtering, sorting, pagination-like strategies, and efficient model access patterns.

# 🗁 Battery Optimization

Battery consumption is affected by:

* CPU activity.
* Network requests.
* Location services.
* Bluetooth operations.
* Background execution.
* Frequent timers.
* Continuous animations.
* Excessive sensor usage.

# 🗁 Energy-Efficient Background Work

Use system-managed scheduling APIs when work can be deferred.

Relevant frameworks include:

* BackgroundTasks.
* URLSession background configurations.
* UserNotifications.
* Core Location.

Avoid keeping the application active unnecessarily.

# 🗁 BackgroundTasks Framework

The BackgroundTasks framework allows the system to schedule appropriate background work.

Common task types:

| Task Type | Purpose |
|---|---|
| `BGAppRefreshTask` | Short background content refresh |
| `BGProcessingTask` | Longer deferred processing |
| `BGContinuedProcessingTask` | Supported continued processing initiated by the user on compatible systems |

The system determines when scheduled background work runs.

Example task registration:

```swift
import BackgroundTasks

func registerBackgroundTasks() {
    BGTaskScheduler.shared.register(
        forTaskWithIdentifier: "com.example.refresh",
        using: nil
    ) { task in

        guard let refreshTask = task as? BGAppRefreshTask else {
            task.setTaskCompleted(success: false)
            return
        }

        handleRefreshTask(refreshTask)
    }
}
```

The identifier must be configured in the application's permitted background task identifiers.

# 🗁 Scheduling a Background Refresh

```swift
import BackgroundTasks

func scheduleRefresh() {
    let request = BGAppRefreshTaskRequest(
        identifier: "com.example.refresh"
    )

    request.earliestBeginDate = Date(
        timeIntervalSinceNow: 15 * 60
    )

    do {
        try BGTaskScheduler.shared.submit(request)
    } catch {
        print("Background scheduling failed: \(error)")
    }
}
```

`earliestBeginDate` specifies the earliest time the task may begin. It does not guarantee execution at that time.

# 🗁 Handling Background Task Expiration

Background tasks must report completion and handle expiration.

```swift
func handleRefreshTask(_ task: BGAppRefreshTask) {
    scheduleRefresh()

    let operation = Task {
        do {
            try await refreshApplicationData()
            task.setTaskCompleted(success: true)
        } catch {
            task.setTaskCompleted(success: false)
        }
    }

    task.expirationHandler = {
        operation.cancel()
    }
}
```

Production implementations should ensure completion is reported exactly once and cancellation is handled correctly.

# 🗁 Application Startup Performance

Application startup time affects the first impression and perceived quality of an application.

Common causes of slow startup include:

* Heavy initialization.
* Synchronous database operations.
* Excessive dependency loading.
* Large configuration files.
* Synchronous network requests.
* Unnecessary startup analytics.
* Complex initial view construction.

# 🗁 Optimizing Application Launch

Recommended practices:

* Keep startup initialization minimal.
* Defer nonessential work.
* Avoid synchronous network requests.
* Load expensive resources when required.
* Initialize services lazily when appropriate.
* Reduce unnecessary dependencies.
* Avoid blocking the main thread.
* Profile launch behavior with Instruments.

# 🗁 Lazy Initialization

Swift supports lazy stored properties.

```swift
final class DataManager {

    lazy var database = DatabaseManager()

    func loadData() {
        database.fetchRecords()
    }
}
```

The database manager is initialized when the property is first accessed.

Lazy initialization is useful when a dependency is expensive to create and may not be needed immediately.

# 🗁 App Thinning and Binary Size

App size affects download time, installation time, and storage consumption.

Apple's app distribution technologies include:

* App thinning.
* App slicing.
* Bitcode-related historical build behavior.
* On-demand resources.

App thinning helps deliver device-specific application resources rather than unnecessary resources for every device.

# 🗁 Reducing Application Size

* Remove unused assets.
* Remove unnecessary frameworks.
* Avoid bundling duplicate resources.
* Optimize images and media.
* Remove unused localization resources when appropriate.
* Review build settings.
* Avoid shipping development-only resources.
* Inspect the archived application size.

Use Xcode's archive and distribution reports to understand the delivered application size.

# 🗁 Concurrency and Thread Safety

Concurrency allows multiple tasks to make progress without blocking the application interface.

However, concurrent access to shared mutable state can cause data races.

Swift provides actors to protect isolated mutable state.

```swift
actor DataStore {

    private var items: [String] = []

    func add(_ item: String) {
        items.append(item)
    }

    func getItems() -> [String] {
        items
    }
}
```

Use the actor:

```swift
let store = DataStore()

await store.add("iOS")
let items = await store.getItems()
```

Actors help protect mutable state, but they do not automatically make every application operation faster.

# 🗁 Avoiding Excessive Task Creation

Creating too many concurrent tasks can increase scheduling overhead and resource consumption.

Prefer:

* Structured concurrency.
* Task groups with controlled workloads.
* Bounded concurrency.
* Cancellation of obsolete tasks.
* Appropriate task priorities.

Example task group:

```swift
func processItems(_ items: [Int]) async -> [Int] {
    await withTaskGroup(of: Int.self) { group in

        for item in items {
            group.addTask {
                item * 2
            }
        }

        var results: [Int] = []

        for await result in group {
            results.append(result)
        }

        return results
    }
}
```

For large collections, limit the number of concurrent tasks rather than creating an unbounded number of tasks at once.

# 🗁 Application Responsiveness

Responsiveness means that the application reacts to user actions within an acceptable time.

Examples of responsiveness problems:

* Buttons appear unresponsive.
* Scrolling freezes.
* Navigation takes too long.
* Loading indicators do not appear.
* Input fields lag.
* Animations stutter.

Use loading states for operations that require time.

```swift
import SwiftUI

struct LoadingView: View {

    @State private var isLoading = false

    var body: some View {
        VStack {
            Button("Load Data") {
                Task {
                    isLoading = true

                    defer {
                        isLoading = false
                    }

                    await loadData()
                }
            }

            if isLoading {
                ProgressView("Loading...")
            }
        }
    }

    private func loadData() async {
        try? await Task.sleep(for: .seconds(2))
    }
}
```

In production, handle errors explicitly rather than silently ignoring them.

# 🗁 Memory Warning Handling

iOS may notify applications when memory pressure increases.

UIKit applications can respond through view controller lifecycle methods and application notifications.

```swift
override func didReceiveMemoryWarning() {
    super.didReceiveMemoryWarning()

    // Release nonessential cached resources.
}
```

This method is available on UIKit view controllers.

For SwiftUI applications, manage caches and resource lifetimes through suitable services and memory-aware design rather than relying on a single view lifecycle callback.

# 🗁 Performance Monitoring in Production

Performance should be monitored after application release.

Useful monitoring areas include:

* Application launch time.
* Hang rates.
* Crash rates.
* Memory usage.
* Network performance.
* Battery impact.
* UI responsiveness.

Xcode Organizer provides performance and diagnostic information for applications distributed through Apple's ecosystem.

MetricKit provides access to aggregated performance and diagnostic metrics.

# 🗁 MetricKit

MetricKit allows applications to receive performance and diagnostic reports.

Import the framework:

```swift
import MetricKit
```

Implement a subscriber:

```swift
import MetricKit

final class MetricsManager: NSObject, MXMetricManagerSubscriber {

    func startMonitoring() {
        MXMetricManager.shared.add(self)
    }

    func stopMonitoring() {
        MXMetricManager.shared.remove(self)
    }

    func didReceive(
        _ payloads: [MXMetricPayload]
    ) {

        for payload in payloads {
            print(payload)
        }
    }

    func didReceive(
        _ payloads: [MXDiagnosticPayload]
    ) {

        for payload in payloads {
            print(payload)
        }
    }
}
```

MetricKit delivers aggregated reports rather than acting as a real-time profiler.

Use Instruments during development and MetricKit for suitable production diagnostics.

# 🗁 Performance Optimization Checklist

**CPU**

* [ ] Identify CPU-intensive functions.
* [ ] Move suitable work away from the main thread.
* [ ] Use asynchronous operations.
* [ ] Avoid unnecessary computations.
* [ ] Control concurrent task execution.

**Memory**

* [ ] Investigate retain cycles.
* [ ] Release unused resources.
* [ ] Optimize image decoding.
* [ ] Use caching appropriately.
* [ ] Monitor memory allocations.
* [ ] Test under memory pressure.

**UI**

* [ ] Use lazy containers for large collections.
* [ ] Maintain stable view identity.
* [ ] Optimize table and collection view cell reuse.
* [ ] Avoid expensive view computations.
* [ ] Profile rendering performance.
* [ ] Test scrolling and animations.

**Networking**

* [ ] Reduce unnecessary requests.
* [ ] Use caching where appropriate.
* [ ] Optimize payload sizes.
* [ ] Implement pagination.
* [ ] Handle retries carefully.
* [ ] Avoid blocking the main thread.

**Storage**

* [ ] Optimize database queries.
* [ ] Use appropriate indexes.
* [ ] Fetch data in batches.
* [ ] Avoid unnecessary file operations.
* [ ] Test persistence performance.

**Battery**

* [ ] Reduce unnecessary background activity.
* [ ] Avoid excessive polling.
* [ ] Optimize location usage.
* [ ] Schedule deferred work appropriately.
* [ ] Monitor energy consumption.

**Production**

* [ ] Profile release builds.
* [ ] Monitor application metrics.
* [ ] Investigate crashes and hangs.
* [ ] Compare performance across releases.
* [ ] Validate improvements with measurements.

# 🗁 Official Documentation

* [Improving Your App's Performance](https://developer.apple.com/documentation/xcode/improving-your-app-s-performance)
* [Instruments](https://developer.apple.com/documentation/xcode/instruments)
* [Swift Performance](https://developer.apple.com/documentation/swift)
* [Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)
* [Swift Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
* [Grand Central Dispatch](https://developer.apple.com/documentation/dispatch)
* [BackgroundTasks](https://developer.apple.com/documentation/backgroundtasks)
* [MetricKit](https://developer.apple.com/documentation/metrickit)
* [Core Animation](https://developer.apple.com/documentation/quartzcore)
* [URLSession](https://developer.apple.com/documentation/foundation/urlsession)
