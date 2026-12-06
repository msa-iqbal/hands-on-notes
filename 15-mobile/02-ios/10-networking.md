# iOS Networking

Networking enables iOS applications to communicate with remote servers, web services, and other network resources.

It is commonly used for:

* Fetching data from REST APIs.
* Sending user information to servers.
* Authentication and authorization.
* Uploading files and images.
* Downloading documents and media.
* Real-time communication.
* Synchronizing application data.
* Communicating with cloud services.

iOS provides networking APIs through frameworks such as Foundation, URLSession, Network, and WebKit.

# 🗁 Networking Fundamentals

### 🖆 Client-Server Architecture

Most mobile applications use a client-server architecture.

The iOS application acts as a client that sends requests to a remote server and processes the responses.

```mermaid
flowchart TD
    A["iOS Application"] --> B["Network Request"]
    B --> C["Internet"]
    C --> D["Backend Server"]
    D --> E["Database"]
    E --> D
    D --> F["HTTP Response"]
    F --> C
    C --> G["iOS Application"]
    G --> H["Update UI"]
```

### 🖆 Common Networking Protocols

| Protocol | Purpose |
|---|---|
| HTTP | Web communication |
| HTTPS | Encrypted HTTP communication |
| TCP | Reliable transport communication |
| UDP | Connectionless transport communication |
| WebSocket | Full-duplex real-time communication |
| DNS | Domain name resolution |
| TLS | Transport encryption |

### 🖆 HTTP Request Methods

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create or submit resources |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |
| HEAD | Retrieve response headers |

### 🖆 HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

# 🗁 URLSession

`URLSession` is Apple's primary Foundation API for network communication.

It supports:

* HTTP and HTTPS requests.
* Data transfer.
* File uploads.
* File downloads.
* Background transfers.
* Authentication challenges.
* Request and response handling.
* Network caching.

### 🖆 URLSession Architecture

```mermaid
flowchart TD
    A["iOS Application"] --> B["URLRequest"]
    B --> C["URLSession"]
    C --> D["Network Connection"]
    D --> E["Remote API"]
    E --> F["HTTP Response"]
    F --> G["URLSession"]
    G --> H["Application Data"]
```

### 🖆 Import Foundation

```swift
import Foundation
```

### 🖆 Create a URLSession

```swift
import Foundation

let session = URLSession.shared
```

`URLSession.shared` provides a shared session with default configuration.

For custom requirements, create a session using `URLSessionConfiguration`.

### 🖆 Create a URL

```swift
import Foundation

let url = URL(
    string: "https://api.example.com/users"
)
```

A URL should be validated before using it in a network request.

### 🖆 Perform a GET Request

```swift
import Foundation

guard let url = URL(
    string: "https://api.example.com/users"
) else {
    fatalError("Invalid URL")
}

let task = URLSession.shared.dataTask(
    with: url
) { data, response, error in

    if let error = error {
        print("Network error:", error)
        return
    }

    guard let httpResponse = response as? HTTPURLResponse else {
        print("Invalid response")
        return
    }

    guard (200...299).contains(httpResponse.statusCode) else {
        print("HTTP status:", httpResponse.statusCode)
        return
    }

    guard let data = data else {
        print("No response data")
        return
    }

    print("Received bytes:", data.count)
}

task.resume()
```

The `dataTask` method creates a task but does not start it automatically. Calling `resume()` begins the request.

# 🗁 URLRequest

`URLRequest` represents an HTTP request.

It allows developers to configure:

* Request URL.
* HTTP method.
* Request headers.
* Request body.
* Timeout interval.
* Cache policy.

### 🖆 Create a URLRequest

```swift
import Foundation

guard let url = URL(
    string: "https://api.example.com/users"
) else {
    fatalError("Invalid URL")
}

var request = URLRequest(url: url)

request.httpMethod = "GET"

request.setValue(
    "application/json",
    forHTTPHeaderField: "Accept"
)

request.timeoutInterval = 30
```

### 🖆 HTTP Headers

HTTP headers provide additional information about requests and responses.

Common request headers include:

| Header | Purpose |
|---|---|
| Accept | Expected response format |
| Content-Type | Request body format |
| Authorization | Authentication credentials |
| User-Agent | Client identification |
| Cache-Control | Caching behavior |

### 🖆 Send Custom Headers

```swift
request.setValue(
    "application/json",
    forHTTPHeaderField: "Content-Type"
)

request.setValue(
    "Bearer YOUR_ACCESS_TOKEN",
    forHTTPHeaderField: "Authorization"
)
```

Authentication tokens should be retrieved from secure storage rather than hardcoded into application source code.

# 🗁 HTTP POST Requests

POST requests commonly submit data to remote APIs.

### 🖆 Create a POST Request

```swift
import Foundation

struct CreateUserRequest: Codable {

    let name: String
    let email: String
}

guard let url = URL(
    string: "https://api.example.com/users"
) else {
    fatalError("Invalid URL")
}

let user = CreateUserRequest(
    name: "Muhammad",
    email: "user@example.com"
)

var request = URLRequest(url: url)

request.httpMethod = "POST"

request.setValue(
    "application/json",
    forHTTPHeaderField: "Content-Type"
)

request.setValue(
    "application/json",
    forHTTPHeaderField: "Accept"
)

do {
    request.httpBody = try JSONEncoder().encode(user)

} catch {
    print("Encoding failed:", error)
}
```

### 🖆 Execute the POST Request

```swift
URLSession.shared.dataTask(
    with: request
) { data, response, error in

    if let error = error {
        print("Request failed:", error)
        return
    }

    guard let response = response as? HTTPURLResponse else {
        return
    }

    print("Status:", response.statusCode)

    if let data = data {
        print(String(decoding: data, as: UTF8.self))
    }

}.resume()
```

# 🗁 PUT, PATCH, and DELETE Requests

These HTTP methods are commonly used to update and remove server resources.

### 🖆 PUT Request

```swift
var request = URLRequest(
    url: URL(
        string: "https://api.example.com/users/1"
    )!
)

request.httpMethod = "PUT"
request.setValue(
    "application/json",
    forHTTPHeaderField: "Content-Type"
)

let updatedUser = CreateUserRequest(
    name: "Updated Name",
    email: "updated@example.com"
)

request.httpBody = try JSONEncoder().encode(
    updatedUser
)
```

### 🖆 PATCH Request

```swift
var request = URLRequest(
    url: URL(
        string: "https://api.example.com/users/1"
    )!
)

request.httpMethod = "PATCH"

request.setValue(
    "application/json",
    forHTTPHeaderField: "Content-Type"
)

let changes = [
    "name": "New Name"
]

request.httpBody = try JSONSerialization.data(
    withJSONObject: changes
)
```

### 🖆 DELETE Request

```swift
var request = URLRequest(
    url: URL(
        string: "https://api.example.com/users/1"
    )!
)

request.httpMethod = "DELETE"

URLSession.shared.dataTask(
    with: request
) { _, response, error in

    if let error = error {
        print("Delete failed:", error)
        return
    }

    if let response = response as? HTTPURLResponse {
        print("Status:", response.statusCode)
    }

}.resume()
```

# 🗁 Async and Await Networking

Modern Swift supports structured concurrency through `async` and `await`.

This makes asynchronous networking code easier to read and maintain.

### 🖆 Async GET Request

```swift
import Foundation

func fetchData() async throws -> Data {

    guard let url = URL(
        string: "https://api.example.com/users"
    ) else {
        throw URLError(.badURL)
    }

    let (data, response) = try await URLSession.shared.data(
        from: url
    )

    guard let httpResponse = response as? HTTPURLResponse else {
        throw URLError(.badServerResponse)
    }

    guard (200...299).contains(httpResponse.statusCode) else {
        throw URLError(.badServerResponse)
    }

    return data
}
```

### 🖆 Call an Async Function

```swift
Task {

    do {
        let data = try await fetchData()

        print("Received:", data.count, "bytes")

    } catch {
        print("Request failed:", error)
    }
}
```

### 🖆 Async POST Request

```swift
import Foundation

func createUser(
    name: String,
    email: String
) async throws {

    guard let url = URL(
        string: "https://api.example.com/users"
    ) else {
        throw URLError(.badURL)
    }

    var request = URLRequest(url: url)

    request.httpMethod = "POST"

    request.setValue(
        "application/json",
        forHTTPHeaderField: "Content-Type"
    )

    let payload = [
        "name": name,
        "email": email
    ]

    request.httpBody = try JSONSerialization.data(
        withJSONObject: payload
    )

    let (_, response) = try await URLSession.shared.data(
        for: request
    )

    guard let httpResponse = response as? HTTPURLResponse,
          (200...299).contains(httpResponse.statusCode) else {
        throw URLError(.badServerResponse)
    }
}
```

# 🗁 JSON API Integration

Most REST APIs exchange information using JSON.

Swift provides `Codable` for encoding and decoding JSON data.

### 🖆 Define a Response Model

```swift
import Foundation

struct User: Codable, Identifiable {

    let id: Int
    let name: String
    let email: String
}
```

### 🖆 Decode JSON Response

```swift
import Foundation

func fetchUsers() async throws -> [User] {

    guard let url = URL(
        string: "https://api.example.com/users"
    ) else {
        throw URLError(.badURL)
    }

    let (data, response) = try await URLSession.shared.data(
        from: url
    )

    guard let httpResponse = response as? HTTPURLResponse,
          (200...299).contains(httpResponse.statusCode) else {
        throw URLError(.badServerResponse)
    }

    return try JSONDecoder().decode(
        [User].self,
        from: data
    )
}
```

### 🖆 Handle Different JSON Key Names

Sometimes an API uses snake_case while Swift uses camelCase.

```swift
struct UserProfile: Codable {

    let firstName: String
    let lastName: String
    let emailAddress: String

    enum CodingKeys: String, CodingKey {

        case firstName = "first_name"
        case lastName = "last_name"
        case emailAddress = "email_address"
    }
}
```

Alternatively, configure the decoder:

```swift
let decoder = JSONDecoder()

decoder.keyDecodingStrategy = .convertFromSnakeCase
```

When using automatic key conversion, model properties should use the corresponding camelCase names.

# 🗁 Networking with SwiftUI

SwiftUI can integrate networking through observable models and asynchronous tasks.

### 🖆 Create a ViewModel

```swift
import SwiftUI

@MainActor
@Observable
final class UserViewModel {

    var users: [User] = []
    var isLoading = false
    var errorMessage: String?

    func loadUsers() async {

        isLoading = true
        errorMessage = nil

        defer {
            isLoading = false
        }

        do {
            users = try await fetchUsers()

        } catch {
            errorMessage = error.localizedDescription
        }
    }
}
```

### 🖆 Display API Data in SwiftUI

```swift
import SwiftUI

struct UsersView: View {

    @State private var viewModel = UserViewModel()

    var body: some View {

        NavigationStack {

            Group {

                if viewModel.isLoading {

                    ProgressView("Loading users...")

                } else if let error = viewModel.errorMessage {

                    ContentUnavailableView(
                        "Unable to Load Users",
                        systemImage: "wifi.exclamationmark",
                        description: Text(error)
                    )

                } else {

                    List(viewModel.users) { user in

                        VStack(alignment: .leading) {

                            Text(user.name)
                                .font(.headline)

                            Text(user.email)
                                .font(.subheadline)
                        }
                    }
                }
            }
            .navigationTitle("Users")
            .task {
                await viewModel.loadUsers()
            }
        }
    }
}
```

This example uses the Observation framework and modern SwiftUI state management.

# 🗁 URLComponents and Query Parameters

`URLComponents` helps construct URLs with query parameters safely.

### 🖆 Create a URL with Query Parameters

```swift
import Foundation

var components = URLComponents(
    string: "https://api.example.com/users"
)

components?.queryItems = [

    URLQueryItem(
        name: "page",
        value: "1"
    ),

    URLQueryItem(
        name: "limit",
        value: "20"
    ),

    URLQueryItem(
        name: "search",
        value: "Muhammad"
    )
]

if let url = components?.url {
    print(url)
}
```

This avoids manually constructing query strings and handles URL encoding.

# 🗁 File Uploading

iOS applications can upload files using URLSession.

Common upload use cases include:

* Profile pictures.
* Documents.
* Videos.
* Attachments.
* User-generated media.

### 🖆 Upload Data

```swift
import Foundation

func uploadFile(
    data: Data,
    to url: URL
) async throws {

    var request = URLRequest(url: url)

    request.httpMethod = "POST"

    request.setValue(
        "application/octet-stream",
        forHTTPHeaderField: "Content-Type"
    )

    let (_, response) = try await URLSession.shared.upload(
        for: request,
        from: data
    )

    guard let httpResponse = response as? HTTPURLResponse,
          (200...299).contains(httpResponse.statusCode) else {
        throw URLError(.badServerResponse)
    }
}
```

### 🖆 Multipart Form Data

Many APIs require multipart form data for uploading images and documents.

A multipart request contains boundaries separating individual form fields and file contents.

```swift
import Foundation

func createMultipartBody(
    boundary: String,
    filename: String,
    fileData: Data
) -> Data {

    var body = Data()

    body.append(
        Data("--\(boundary)\r\n".utf8)
    )

    body.append(
        Data(
            "Content-Disposition: form-data; name=\"file\"; filename=\"\(filename)\"\r\n".utf8
        )
    )

    body.append(
        Data("Content-Type: application/octet-stream\r\n\r\n".utf8)
    )

    body.append(fileData)

    body.append(
        Data("\r\n--\(boundary)--\r\n".utf8)
    )

    return body
}
```

Use a unique boundary for each multipart request and ensure that the request's Content-Type header contains the same boundary.

# 🗁 File Downloading

URLSession supports downloading files from remote servers.

### 🖆 Download a File

```swift
import Foundation

func downloadFile(
    from url: URL
) async throws -> URL {

    let (temporaryURL, response) = try await URLSession.shared.download(
        from: url
    )

    guard let httpResponse = response as? HTTPURLResponse,
          (200...299).contains(httpResponse.statusCode) else {
        throw URLError(.badServerResponse)
    }

    let documentsURL = FileManager.default.urls(
        for: .documentDirectory,
        in: .userDomainMask
    )[0]

    let destinationURL = documentsURL.appendingPathComponent(
        url.lastPathComponent
    )

    if FileManager.default.fileExists(
        atPath: destinationURL.path
    ) {
        try FileManager.default.removeItem(
            at: destinationURL
        )
    }

    try FileManager.default.moveItem(
        at: temporaryURL,
        to: destinationURL
    )

    return destinationURL
}
```

Downloaded temporary files must be moved to a persistent application directory before the temporary file is removed.

# 🗁 Background Networking

Background networking allows certain network transfers to continue when an application is suspended or no longer active.

URLSession provides background configurations for supported upload and download tasks.

### 🖆 Create a Background Session

```swift
import Foundation

let configuration = URLSessionConfiguration.background(
    withIdentifier: "com.example.app.background-downloads"
)

configuration.sessionSendsLaunchEvents = true

let backgroundSession = URLSession(
    configuration: configuration,
    delegate: nil,
    delegateQueue: nil
)
```

A background session should normally use a delegate to receive transfer events and handle completion.

### 🖆 Background Transfer Considerations

* Use a stable, unique session identifier.
* Persist information about outstanding transfers.
* Handle application relaunch events.
* Implement appropriate URLSession delegate methods.
* Handle authentication and server errors.
* Account for system scheduling.
* Do not assume transfers execute immediately.

Background sessions are intended for supported file transfers rather than arbitrary continuous background execution.

# 🗁 WebSocket Networking

WebSockets provide persistent, bidirectional communication between a client and a server.

They are useful for:

* Live chat.
* Real-time notifications.
* Multiplayer applications.
* Live dashboards.
* Collaborative applications.
* Streaming event updates.

### 🖆 WebSocket Communication

```mermaid
sequenceDiagram
    participant App as iOS Application
    participant Server as WebSocket Server

    App->>Server: Open WebSocket Connection
    Server-->>App: Connection Established
    App->>Server: Send Message
    Server-->>App: Receive Message
    Server->>App: Push Real-Time Event
    App-->>Server: Acknowledge or Respond
    App->>Server: Close Connection
```

### 🖆 Create a WebSocket Connection

```swift
import Foundation

let url = URL(
    string: "wss://example.com/socket"
)!

let webSocketTask = URLSession.shared.webSocketTask(
    with: url
)

webSocketTask.resume()
```

### 🖆 Send a Message

```swift
let message = URLSessionWebSocketTask.Message.string(
    "Hello Server"
)

webSocketTask.send(message) { error in

    if let error = error {
        print("Send failed:", error)
    }
}
```

### 🖆 Receive a Message

```swift
func receiveMessage(
    from task: URLSessionWebSocketTask
) {

    task.receive { result in

        switch result {

        case .success(let message):

            switch message {

            case .string(let text):
                print("Received:", text)

            case .data(let data):
                print("Received bytes:", data.count)

            @unknown default:
                break
            }

            receiveMessage(from: task)

        case .failure(let error):

            print("Receive failed:", error)
        }
    }
}
```

### 🖆 Close a WebSocket Connection

```swift
webSocketTask.cancel(
    with: .normalClosure,
    reason: nil
)
```

Production implementations should also handle reconnection, heartbeat messages, authentication expiration, and network interruptions.

# 🗁 Network Framework

The Network framework provides lower-level networking capabilities.

It supports:

* TCP connections.
* UDP connections.
* Network listeners.
* Connection state monitoring.
* Network path monitoring.
* Custom networking protocols.

### 🖆 Monitor Network Path

`NWPathMonitor` can observe changes in the network path available to an application.

```swift
import Network

final class NetworkMonitor {

    private let monitor = NWPathMonitor()

    private let queue = DispatchQueue(
        label: "NetworkMonitor"
    )

    func start() {

        monitor.pathUpdateHandler = { path in

            if path.status == .satisfied {

                print("Network available")

                if path.usesInterfaceType(.wifi) {
                    print("Connected through Wi-Fi")
                }

                if path.usesInterfaceType(.cellular) {
                    print("Connected through cellular")
                }

            } else {

                print("No usable network path")
            }
        }

        monitor.start(queue: queue)
    }

    func stop() {

        monitor.cancel()
    }
}
```

Network path monitoring indicates the availability of a network path. It does not guarantee that a particular server is reachable or that an API request will succeed.

# 🗁 Network Connectivity and Offline Support

Mobile devices frequently switch between Wi-Fi, cellular networks, and offline states.

Applications should handle network changes gracefully.

### 🖆 Connectivity States

| State | Description |
|---|---|
| Connected | A usable network path is available |
| Disconnected | No usable network path is available |
| Limited | Network is available but service may be unreliable |
| Interrupted | An existing connection has been interrupted |

### 🖆 Offline-First Architecture

An offline-first application prioritizes local data availability and synchronizes changes with a remote server when connectivity is available.

```mermaid
flowchart TD
    A["User Action"] --> B["Local Database"]
    B --> C["Update UI"]
    B --> D["Pending Synchronization Queue"]
    D --> E{"Network Available?"}
    E -->|"No"| D
    E -->|"Yes"| F["Remote API"]
    F --> G{"Synchronization Successful?"}
    G -->|"No"| D
    G -->|"Yes"| H["Update Sync Status"]
```

### 🖆 Offline-First Best Practices

* Store important application data locally.
* Queue changes that require synchronization.
* Retry failed operations with appropriate backoff.
* Resolve conflicting updates.
* Track synchronization status.
* Avoid duplicate submissions.
* Make retry operations idempotent where possible.
* Provide clear offline feedback.

# 🗁 Network Security

Network security protects data while it travels between an application and remote services.

### 🖆 HTTPS

HTTPS uses TLS to protect HTTP communication.

It provides:

* Encryption.
* Server authentication.
* Data integrity.

Applications should use HTTPS endpoints for sensitive communication.

### 🖆 App Transport Security

App Transport Security (ATS) applies security requirements to URL Loading System connections.

It encourages secure connections and helps prevent insecure network communication.

ATS is enabled by default for standard URLSession connections.

Avoid broad ATS exceptions. Configure narrowly scoped exceptions only when a legitimate requirement exists.

### 🖆 Certificate Validation

TLS certificate validation helps verify the identity of the remote server.

URLSession performs standard certificate validation automatically.

Custom authentication challenge handling should preserve appropriate trust evaluation rather than accepting arbitrary certificates.

### 🖆 Authentication

Common API authentication approaches include:

* Bearer tokens.
* OAuth 2.0.
* OpenID Connect.
* API keys.
* Session cookies.

Store sensitive authentication credentials securely, preferably using Keychain.

### 🖆 Certificate Pinning

Certificate or public-key pinning restricts which server identities an application accepts.

It can provide additional protection in specific threat models, but introduces operational complexity.

Certificate rotation, backup pins, recovery procedures, and server changes must be planned carefully.

# 🗁 Error Handling and Retry Strategies

Network requests can fail for several reasons.

Examples include:

* No network connection.
* Request timeout.
* DNS resolution failure.
* Server unavailable.
* Authentication failure.
* Invalid response.
* Rate limiting.
* Data decoding failure.

### 🖆 Common URLError Values

| Error | Meaning |
|---|---|
| `notConnectedToInternet` | No network connection |
| `timedOut` | Request timed out |
| `cannotFindHost` | Host could not be found |
| `cannotConnectToHost` | Connection failed |
| `networkConnectionLost` | Network connection was lost |
| `badURL` | Invalid URL |
| `cancelled` | Request was cancelled |
| `badServerResponse` | Invalid server response |

### 🖆 Retry with Exponential Backoff

Exponential backoff increases the delay between successive retry attempts.

```swift
import Foundation

func retryRequest<T>(
    maxAttempts: Int = 3,
    operation: () async throws -> T
) async throws -> T {

    var attempt = 0

    while true {

        do {
            return try await operation()

        } catch {

            attempt += 1

            guard attempt < maxAttempts else {
                throw error
            }

            let delay = UInt64(
                pow(2.0, Double(attempt - 1)) * 1_000_000_000
            )

            try await Task.sleep(
                nanoseconds: delay
            )
        }
    }
}
```

This is a basic retry implementation. Production retry policies should distinguish transient errors from permanent errors and respect server-provided retry instructions such as `Retry-After`.

# 🗁 Network Performance

Efficient networking improves application responsiveness and reduces unnecessary resource consumption.

### 🖆 Performance Best Practices

* Use asynchronous networking APIs.
* Reuse URLSession instances where appropriate.
* Configure request timeouts.
* Use pagination for large datasets.
* Compress large payloads when supported.
* Cache reusable responses.
* Avoid unnecessary API calls.
* Cancel obsolete requests.
* Use background transfers for appropriate large files.
* Monitor network performance.
* Handle slow and unstable connections.

### 🖆 Request Cancellation

Swift concurrency supports cancellation through `Task`.

```swift
import Foundation

var currentTask: Task<Void, Never>?

func loadUsers() {

    currentTask?.cancel()

    currentTask = Task {

        do {

            let users = try await fetchUsers()

            try Task.checkCancellation()

            print(users.count)

        } catch is CancellationError {

            print("Request cancelled")

        } catch {

            print("Request failed:", error)
        }
    }
}
```

Cancellation should be propagated to the underlying operation where supported. For URLSession's async APIs, task cancellation is integrated with the request.

# 🗁 Networking Testing and Debugging

Networking should be tested under both normal and failure conditions.

### 🖆 URLProtocol

`URLProtocol` can be used to intercept URL loading requests in tests.

It is useful for creating mock network responses without depending on a live API.

### 🖆 URLSessionConfiguration for Testing

```swift
import Foundation

let configuration = URLSessionConfiguration.ephemeral

configuration.protocolClasses = [
    MockURLProtocol.self
]

let testSession = URLSession(
    configuration: configuration
)
```

`MockURLProtocol` is a custom URLProtocol subclass implemented by the test target to provide controlled responses.

### 🖆 Network Testing Scenarios

* Successful API responses.
* Invalid JSON.
* Server errors.
* Unauthorized requests.
* Request timeouts.
* Empty responses.
* Network interruptions.
* Cancelled requests.
* Large file transfers.
* Expired authentication tokens.

### 🖆 Debugging Tools

| Tool | Purpose |
|---|---|
| Xcode Console | Inspect application logs |
| Instruments | Analyze performance |
| Network Link Conditioner | Simulate network conditions |
| Charles Proxy | Inspect HTTP traffic |
| Proxyman | Inspect and debug network requests |
| XCTest | Test networking behavior |

When inspecting traffic, use appropriate test environments and protect production credentials and user data.

# 🗁 Common Networking Problems

### 🖆 ATS Connection Error

Possible causes:

* Insecure HTTP endpoint.
* Invalid TLS configuration.
* Unsupported server security configuration.

Use HTTPS and configure the server's TLS settings correctly.

### 🖆 JSON Decoding Error

Possible causes:

* API response structure changed.
* Incorrect model properties.
* Missing required fields.
* Incorrect data types.
* Unexpected null values.

Inspect the actual response and update the Codable model or decoding strategy.

### 🖆 Request Timeout

Possible causes:

* Slow server response.
* Unstable network.
* DNS resolution delays.
* Large file transfer.

Review timeout configuration, server performance, and transfer strategy.

### 🖆 Authentication Failure

Possible causes:

* Expired token.
* Invalid credentials.
* Missing Authorization header.
* Incorrect token format.
* Insufficient permissions.

Implement secure token storage and appropriate authentication renewal flows.

### 🖆 Duplicate Requests

Possible causes:

* Multiple SwiftUI view lifecycle events.
* Repeated button actions.
* Missing request cancellation.
* Uncontrolled retry logic.

Use task management, request deduplication, and appropriate loading-state handling.

# 🗁 Networking Architecture Best Practices

Keep networking responsibilities separate from SwiftUI views.

A maintainable application can use the following structure:

```text
Networking/
├── Models/
│   ├── User.swift
│   └── APIError.swift
├── Services/
│   ├── APIClient.swift
│   ├── UserService.swift
│   └── AuthenticationService.swift
├── NetworkConfiguration.swift
└── NetworkMonitor.swift
```

### 🖆 Recommended Responsibilities

| Component | Responsibility |
|---|---|
| Models | API request and response structures |
| APIClient | Shared request execution |
| Services | Feature-specific API operations |
| ViewModels | UI state and application logic |
| NetworkMonitor | Network path monitoring |
| NetworkConfiguration | Base URLs and session configuration |

### 🖆 API Client Example

```swift
import Foundation

enum APIError: Error {

    case invalidResponse
    case unsuccessfulStatusCode(Int)
}

final class APIClient {

    private let session: URLSession

    init(
        session: URLSession = .shared
    ) {

        self.session = session
    }

    func request<T: Decodable>(
        _ url: URL,
        as type: T.Type
    ) async throws -> T {

        let (data, response) = try await session.data(
            from: url
        )

        guard let httpResponse = response as? HTTPURLResponse else {
            throw APIError.invalidResponse
        }

        guard (200...299).contains(
            httpResponse.statusCode
        ) else {

            throw APIError.unsuccessfulStatusCode(
                httpResponse.statusCode
            )
        }

        return try JSONDecoder().decode(
            T.self,
            from: data
        )
    }
}
```

### 🖆 Service Example

```swift
import Foundation

final class UserService {

    private let apiClient: APIClient

    init(apiClient: APIClient) {

        self.apiClient = apiClient
    }

    func getUsers() async throws -> [User] {

        guard let url = URL(
            string: "https://api.example.com/users"
        ) else {
            throw URLError(.badURL)
        }

        return try await apiClient.request(
            url,
            as: [User].self
        )
    }
}
```

This separation makes networking easier to test, maintain, and reuse.

# 🗁 Networking Checklist

* [ ] Use HTTPS for API communication.
* [ ] Validate URLs before creating requests.
* [ ] Handle HTTP status codes.
* [ ] Decode JSON using Codable.
* [ ] Handle network errors.
* [ ] Configure appropriate timeouts.
* [ ] Cancel unnecessary requests.
* [ ] Store credentials securely.
* [ ] Implement appropriate retry behavior.
* [ ] Support offline conditions where required.
* [ ] Test unsuccessful responses.
* [ ] Avoid blocking the main thread.
* [ ] Monitor network performance.
* [ ] Protect sensitive information.

# 🗁 Summary

iOS networking provides the foundation for communication between mobile applications and remote services.

Important concepts include:

* Client-server architecture.
* HTTP and HTTPS.
* URLSession.
* URLRequest.
* GET, POST, PUT, PATCH, and DELETE.
* Async and await.
* JSON encoding and decoding.
* SwiftUI networking integration.
* File uploads and downloads.
* Background transfers.
* WebSockets.
* Network framework.
* Offline-first architecture.
* App Transport Security.
* Authentication.
* Error handling and retry strategies.
* Networking performance.
* Testing and debugging.

A well-designed networking layer improves reliability, security, performance, and maintainability in iOS applications.
