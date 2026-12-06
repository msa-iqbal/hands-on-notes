# Android Networking

Android networking enables applications to communicate with remote servers, web services, APIs, and other network-connected devices.

Modern Android applications use networking for:

* Retrieving data from REST APIs.
* Authenticating users.
* Uploading and downloading files.
* Synchronizing application data.
* Sending messages.
* Streaming media.
* Communicating with cloud services.
* Accessing remote databases through backend APIs.

Android provides networking APIs, while libraries such as Retrofit and OkHttp simplify HTTP communication.

This document covers Android networking fundamentals, HTTP, REST APIs, Retrofit, OkHttp, coroutines, JSON serialization, error handling, network security, and testing.

# 🗁 Android Networking Overview

A typical Android application communicates with a backend server through HTTP or HTTPS.

```mermaid
flowchart TD
    A["Android Application"] --> B["Repository"]
    B --> C["API Service"]
    C --> D["OkHttp Client"]
    D --> E["Internet"]
    E --> F["Backend Server"]
    F --> G["Database"]
    F --> H["External Services"]
    H --> F
    G --> F
    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

A common architecture contains:

| Component | Responsibility |
|---|---|
| UI | Displays network data |
| ViewModel | Manages UI-related state |
| Repository | Coordinates data sources |
| API service | Defines remote API operations |
| Retrofit | Converts API definitions into HTTP requests |
| OkHttp | Executes HTTP requests |
| Backend | Processes business logic and data |

# 🗁 Networking Fundamentals

Before implementing networking in Android, understand several fundamental concepts.

**Client**

A client is an application that requests data or services from another system.

Example: An Android application.

**Server**

A server receives requests, processes them, and returns responses.

Example: A backend application built with Spring Boot, Laravel, Django, or Node.js.

**API**

An Application Programming Interface defines how different software components communicate.

**HTTP**

Hypertext Transfer Protocol is commonly used for communication between clients and web servers.

**HTTPS**

HTTPS protects HTTP communication using TLS encryption.

# 🗁 HTTP Request and Response

HTTP communication follows a request-response model.

A client sends a request to a server, and the server returns a response.

```mermaid
sequenceDiagram
    participant App as Android App
    participant API as Backend API
    participant DB as Database

    App->>API: HTTP Request
    API->>DB: Query Data
    DB-->>API: Database Result
    API-->>App: HTTP Response
    App->>App: Update UI
```

An HTTP request commonly contains:

* HTTP method.
* URL.
* Headers.
* Query parameters.
* Request body.

An HTTP response commonly contains:

* Status code.
* Response headers.
* Response body.

# 🗁 HTTP Methods

HTTP methods define the operation requested by the client.

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Submit data or create a resource |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers without the response body |
| OPTIONS | Discover supported communication options |

Example API endpoints:

```text
GET     /api/users
GET     /api/users/10
POST    /api/users
PUT     /api/users/10
PATCH   /api/users/10
DELETE  /api/users/10
```

The exact behavior of an endpoint depends on the backend API contract.

# 🗁 HTTP Status Codes

HTTP status codes describe the result of a request.

| Status code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Applications should handle HTTP errors explicitly instead of assuming every response contains successful data.

# 🗁 JSON Data Format

JSON is a common data interchange format used by REST APIs.

Example JSON response:

```json
{
  "id": 10,
  "name": "Muhammad",
  "email": "user@example.com",
  "active": true
}
```

The Android application converts JSON data into Kotlin objects.

Example Kotlin model:

```kotlin
data class User(
    val id: Int,
    val name: String,
    val email: String,
    val active: Boolean
)
```

JSON serialization libraries perform the conversion between JSON and Kotlin objects.

# 🗁 Internet Permission

Android applications must declare the Internet permission in the manifest to access network resources.

Add:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

For applications that need to inspect general network connectivity, declare:

```xml
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

These are normal permissions and do not require a runtime permission dialog.

The Internet permission allows network access but does not guarantee that a network connection is available.

# 🗁 Main Thread Restrictions

Android applications must not perform blocking network operations on the main thread.

Network operations can take an unpredictable amount of time.

Performing them on the main thread can cause:

* Application freezing.
* Unresponsive UI.
* Application Not Responding (ANR) errors.
* Poor user experience.

Use Kotlin coroutines, asynchronous APIs, or suitable background execution mechanisms.

# 🗁 Android Network Security

Android applications should communicate with remote services securely.

Important practices include:

* Prefer HTTPS.
* Validate server certificates.
* Avoid transmitting passwords over unencrypted connections.
* Do not disable TLS certificate validation.
* Protect authentication tokens.
* Avoid hardcoding production credentials.
* Validate server responses.
* Handle redirects carefully.
* Avoid logging sensitive request or response data.

Modern Android configurations generally restrict cleartext HTTP traffic for applications targeting modern API levels.

# 🗁 Using HttpURLConnection

Android includes `HttpURLConnection` for HTTP communication.

It can be used without an additional HTTP client library.

Example:

```kotlin
suspend fun fetchData(): String = withContext(Dispatchers.IO) {

    val url = URL("https://jsonplaceholder.typicode.com/users")

    val connection = url.openConnection() as HttpURLConnection

    try {
        connection.requestMethod = "GET"
        connection.connectTimeout = 10_000
        connection.readTimeout = 10_000

        val responseCode = connection.responseCode

        val stream = if (responseCode in 200..299) {
            connection.inputStream
        } else {
            connection.errorStream
        }

        val response = stream?.bufferedReader()?.use {
            it.readText()
        }.orEmpty()

        if (responseCode !in 200..299) {
            throw IOException("HTTP error: $responseCode")
        }

        response

    } finally {
        connection.disconnect()
    }
}
```

Required imports:

```kotlin
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.io.IOException
import java.net.HttpURLConnection
import java.net.URL
```

This example runs the blocking network operation on the IO dispatcher.

`HttpURLConnection` is useful for understanding HTTP communication, but larger applications generally benefit from a dedicated HTTP client library.

# 🗁 OkHttp

OkHttp is a popular HTTP client library for Android and JVM applications.

It provides:

* HTTP request execution.
* Connection pooling.
* Request and response handling.
* Interceptors.
* Caching.
* Timeouts.
* TLS support.
* WebSocket support.

Retrofit commonly uses OkHttp as its underlying HTTP client.

# 🗁 OkHttp Dependency

Add:

```kotlin
dependencies {
    implementation("com.squareup.okhttp3:okhttp:<version>")
}
```

Use a compatible stable version.

# 🗁 Creating an OkHttp Client

Example:

```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .build()
```

A shared client instance is generally preferable to creating a new client for every request.

# 🗁 Sending GET Requests with OkHttp

Example:

```kotlin
suspend fun fetchUsers(): String = withContext(Dispatchers.IO) {

    val request = Request.Builder()
        .url("https://jsonplaceholder.typicode.com/users")
        .get()
        .build()

    client.newCall(request).execute().use { response ->

        if (!response.isSuccessful) {
            throw IOException("HTTP error: ${response.code}")
        }

        response.body?.string().orEmpty()
    }
}
```

Required imports:

```kotlin
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import okhttp3.OkHttpClient
import okhttp3.Request
import java.io.IOException
import java.util.concurrent.TimeUnit
```

# 🗁 Sending POST Requests with OkHttp

POST requests commonly contain a request body.

Example:

```kotlin
val json = """
    {
        "name": "Muhammad",
        "email": "user@example.com"
    }
""".trimIndent()

val body = json.toRequestBody(
    "application/json; charset=utf-8".toMediaType()
)

val request = Request.Builder()
    .url("https://example.com/api/users")
    .post(body)
    .build()
```

Execute the request:

```kotlin
val response = client.newCall(request).execute()
```

For blocking execution, use an appropriate background dispatcher and close the response with `use`.

# 🗁 OkHttp Interceptors

Interceptors allow applications to inspect and modify HTTP requests and responses.

Common use cases:

* Adding authentication headers.
* Logging requests during development.
* Adding common headers.
* Measuring request duration.
* Handling selected request transformations.

Example:

```kotlin
val authInterceptor = Interceptor { chain ->

    val originalRequest = chain.request()

    val request = originalRequest.newBuilder()
        .header("Authorization", "Bearer YOUR_ACCESS_TOKEN")
        .build()

    chain.proceed(request)
}
```

Register the interceptor:

```kotlin
val client = OkHttpClient.Builder()
    .addInterceptor(authInterceptor)
    .build()
```

Retrieve authentication tokens from an appropriate secure session-management mechanism rather than hardcoding them.

# 🗁 OkHttp Logging Interceptor

The logging interceptor helps inspect HTTP communication during development.

Dependency:

```kotlin
implementation("com.squareup.okhttp3:logging-interceptor:<version>")
```

Example:

```kotlin
val logging = HttpLoggingInterceptor().apply {
    level = HttpLoggingInterceptor.Level.BODY
}
```

Register:

```kotlin
val client = OkHttpClient.Builder()
    .addInterceptor(logging)
    .build()
```

Do not enable unrestricted body logging in production. Request and response bodies may contain passwords, tokens, personal information, or other sensitive data.

# 🗁 Retrofit

Retrofit is a type-safe HTTP client for Android and JVM applications.

It converts API interfaces into executable HTTP operations.

Retrofit simplifies:

* API endpoint definitions.
* HTTP method declarations.
* Request parameters.
* Request bodies.
* Response conversion.
* Coroutine-based API calls.
* Integration with OkHttp.

# 🗁 Retrofit Dependencies

Add:

```kotlin
dependencies {
    implementation("com.squareup.retrofit2:retrofit:<version>")
    implementation("com.squareup.retrofit2:converter-gson:<version>")
}
```

The Retrofit and converter versions should be compatible.

# 🗁 Creating a Data Model

Create a Kotlin data class matching the API response.

```kotlin
data class User(
    val id: Int,
    val name: String,
    val username: String,
    val email: String
)
```

For a JSON property with a different name, use the appropriate serialization annotation.

# 🗁 Creating an API Interface

Define API endpoints using Retrofit annotations.

```kotlin
interface ApiService {

    @GET("users")
    suspend fun getUsers(): List<User>

    @GET("users/{id}")
    suspend fun getUser(
        @Path("id") userId: Int
    ): User

    @POST("users")
    suspend fun createUser(
        @Body user: User
    ): User
}
```

Important Retrofit annotations:

| Annotation | Purpose |
|---|---|
| `@GET` | HTTP GET request |
| `@POST` | HTTP POST request |
| `@PUT` | HTTP PUT request |
| `@PATCH` | HTTP PATCH request |
| `@DELETE` | HTTP DELETE request |
| `@Path` | URL path parameter |
| `@Query` | URL query parameter |
| `@Body` | Request body |
| `@Header` | Request header |
| `@Headers` | Static request headers |
| `@FormUrlEncoded` | Form-encoded request |
| `@Field` | Form field |

# 🗁 Creating a Retrofit Instance

Create a Retrofit client:

```kotlin
val retrofit = Retrofit.Builder()
    .baseUrl("https://jsonplaceholder.typicode.com/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()
```

Create the API service:

```kotlin
val apiService = retrofit.create(ApiService::class.java)
```

The base URL must end with `/`.

# 🗁 Calling API Methods

A Retrofit service method declared as `suspend` can be called from a coroutine.

Example:

```kotlin
lifecycleScope.launch {

    try {
        val users = apiService.getUsers()

        Log.d("API", "Users: ${users.size}")

    } catch (exception: Exception) {
        Log.e("API", "Request failed", exception)
    }
}
```

Retrofit handles asynchronous network execution for suspend service methods.

Do not wrap a suspend Retrofit request in `Dispatchers.IO` merely because it is a network operation. Retrofit's coroutine integration already performs asynchronous HTTP execution.

# 🗁 Query Parameters

Query parameters are commonly used for searching, filtering, and pagination.

Example API:

```text
GET /api/users?page=2&limit=20
```

Retrofit interface:

```kotlin
@GET("users")
suspend fun getUsers(
    @Query("page") page: Int,
    @Query("limit") limit: Int
): List<User>
```

Call:

```kotlin
apiService.getUsers(
    page = 2,
    limit = 20
)
```

# 🗁 Path Parameters

Path parameters identify a specific resource.

Example:

```text
GET /api/users/10
```

Retrofit interface:

```kotlin
@GET("users/{id}")
suspend fun getUser(
    @Path("id") id: Int
): User
```

Call:

```kotlin
apiService.getUser(10)
```

# 🗁 Request Headers

HTTP headers provide metadata about a request.

Example:

```kotlin
@GET("profile")
suspend fun getProfile(
    @Header("Authorization") token: String
): User
```

Call:

```kotlin
apiService.getProfile(
    "Bearer $accessToken"
)
```

For common authentication headers, an OkHttp interceptor may be more maintainable than passing the same header to every API method.

# 🗁 Request Body

A POST request can send structured JSON data.

Example:

```kotlin
data class CreateUserRequest(
    val name: String,
    val email: String
)
```

API interface:

```kotlin
@POST("users")
suspend fun createUser(
    @Body request: CreateUserRequest
): User
```

Call:

```kotlin
apiService.createUser(
    CreateUserRequest(
        name = "Muhammad",
        email = "user@example.com"
    )
)
```

# 🗁 JSON Serialization

Serialization converts Kotlin objects into JSON.

Deserialization converts JSON into Kotlin objects.

Common libraries include:

| Library | Description |
|---|---|
| Gson | JSON serialization and deserialization |
| Kotlin Serialization | Kotlin-focused serialization library |
| Moshi | JSON library commonly used with Retrofit |
| Jackson | General-purpose data-binding library |

# 🗁 Kotlin Serialization with Retrofit

Add the serialization plugin and dependencies compatible with the Kotlin version.

Example model:

```kotlin
@Serializable
data class User(
    val id: Int,
    val name: String,
    val email: String
)
```

Configure Retrofit with a compatible Kotlin Serialization converter.

```kotlin
val retrofit = Retrofit.Builder()
    .baseUrl("https://example.com/api/")
    .addConverterFactory(
        Json.asConverterFactory(
            "application/json; charset=UTF8".toMediaType()
        )
    )
    .build()
```

Required imports depend on the selected converter artifact and library version.

# 🗁 Repository Pattern

The Repository pattern separates data access from UI logic.

A repository can coordinate:

* Remote API calls.
* Local database queries.
* Cached responses.
* Data synchronization.

Example:

```kotlin
class UserRepository(
    private val apiService: ApiService
) {

    suspend fun getUsers(): List<User> {
        return apiService.getUsers()
    }
}
```

The ViewModel can access the repository without depending directly on Retrofit.

# 🗁 ViewModel and Networking

A ViewModel manages UI-related state and coordinates repository operations.

Example:

```kotlin
class UserViewModel(
    private val repository: UserRepository
) : ViewModel() {

    private val _users = MutableStateFlow<List<User>>(emptyList())
    val users: StateFlow<List<User>> = _users.asStateFlow()

    private val _loading = MutableStateFlow(false)
    val loading: StateFlow<Boolean> = _loading.asStateFlow()

    fun loadUsers() {
        viewModelScope.launch {

            _loading.value = true

            try {
                _users.value = repository.getUsers()
            } finally {
                _loading.value = false
            }
        }
    }
}
```

A production implementation should also expose and handle request errors rather than allowing exceptions to escape without meaningful UI state.

# 🗁 Representing Network UI State

A sealed interface can represent different network states.

```kotlin
sealed interface UiState<out T> {

    data object Loading : UiState<Nothing>

    data class Success<T>(
        val data: T
    ) : UiState<T>

    data class Error(
        val message: String
    ) : UiState<Nothing>
}
```

The ViewModel can expose a single state:

```kotlin
class UserViewModel(
    private val repository: UserRepository
) : ViewModel() {

    private val _uiState =
        MutableStateFlow<UiState<List<User>>>(UiState.Loading)

    val uiState = _uiState.asStateFlow()

    fun loadUsers() {
        viewModelScope.launch {

            _uiState.value = UiState.Loading

            _uiState.value = try {
                UiState.Success(repository.getUsers())
            } catch (exception: IOException) {
                UiState.Error("Network connection failed")
            } catch (exception: HttpException) {
                UiState.Error("Server request failed")
            } catch (exception: Exception) {
                UiState.Error("An unexpected error occurred")
            }
        }
    }
}
```

This structure helps the UI display loading, success, and error states consistently.

# 🗁 Observing Network State in Compose

Compose can collect ViewModel state using lifecycle-aware collection.

```kotlin
@Composable
fun UserScreen(viewModel: UserViewModel) {

    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    when (val state = uiState) {

        is UiState.Loading -> {
            CircularProgressIndicator()
        }

        is UiState.Success -> {
            UserList(users = state.data)
        }

        is UiState.Error -> {
            Text(text = state.message)
        }
    }
}
```

This approach separates UI rendering from network implementation.

# 🗁 Error Handling

Network requests can fail for different reasons.

Common failures include:

* No Internet connection.
* DNS resolution failure.
* Connection timeout.
* Server timeout.
* Invalid request.
* Authentication failure.
* Authorization failure.
* Server-side error.
* Invalid JSON response.
* Unexpected response format.

Applications should distinguish transport errors from HTTP errors and application-level errors.

Example:

```kotlin
try {

    val users = apiService.getUsers()

} catch (exception: IOException) {

    // Network or connection-related failure.

} catch (exception: HttpException) {

    // HTTP response error.

} catch (exception: Exception) {

    // Unexpected application error.
}
```

For user interfaces, convert low-level exceptions into clear, actionable messages without exposing sensitive technical details.

# 🗁 Network Timeouts

Timeouts prevent requests from waiting indefinitely.

Common timeout types include:

| Timeout | Purpose |
|---|---|
| Connect timeout | Maximum time to establish a connection |
| Read timeout | Maximum inactivity while reading response data |
| Write timeout | Maximum inactivity while writing request data |
| Call timeout | Maximum duration of the complete HTTP call |

Configure timeouts using OkHttp:

```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .writeTimeout(30, TimeUnit.SECONDS)
    .callTimeout(45, TimeUnit.SECONDS)
    .build()
```

Choose timeout values according to the application's requirements and expected network conditions.

# 🗁 Retry Mechanisms

Some requests may fail because of temporary network problems.

A retry mechanism can attempt a request again.

Example:

```kotlin
suspend fun <T> retryRequest(
    maxAttempts: Int = 3,
    block: suspend () -> T
): T {

    repeat(maxAttempts - 1) {

        try {
            return block()
        } catch (exception: IOException) {
            delay(1_000)
        }
    }

    return block()
}
```

This is a simplified example.

A production retry policy should:

* Use exponential backoff.
* Add jitter when appropriate.
* Respect server-provided retry instructions.
* Avoid retrying permanent errors.
* Limit the total number of attempts.
* Avoid retrying non-idempotent operations without a safe design.

# 🗁 Pagination

Pagination divides large datasets into smaller responses.

Example:

```text
GET /api/users?page=1&limit=20
GET /api/users?page=2&limit=20
GET /api/users?page=3&limit=20
```

Retrofit interface:

```kotlin
@GET("users")
suspend fun getUsers(
    @Query("page") page: Int,
    @Query("limit") limit: Int
): List<User>
```

Pagination improves:

* Network efficiency.
* Memory usage.
* Initial loading performance.
* User experience.

For larger applications, AndroidX Paging can manage paginated data sources.

# 🗁 Android Paging Library

AndroidX Paging helps applications load large datasets efficiently.

It supports:

* Network pagination.
* Database pagination.
* Combined local and remote data.
* Lazy loading.
* Error handling.
* Load-state management.

The Paging architecture commonly uses:

```text
UI
 |
 v
PagingDataAdapter / LazyPagingItems
 |
 v
Pager
 |
 v
PagingSource
 |
 v
Repository / API
```

For network-backed data, a `PagingSource` can retrieve pages from a remote API.

# 🗁 File Upload

Applications often need to upload documents, images, and other files.

Multipart requests are commonly used for file uploads.

Retrofit example:

```kotlin
@Multipart
@POST("upload")
suspend fun uploadFile(
    @Part file: MultipartBody.Part
): Response<Unit>
```

Create a multipart body:

```kotlin
val requestBody = file.asRequestBody(
    "application/octet-stream".toMediaType()
)

val filePart = MultipartBody.Part.createFormData(
    "file",
    file.name,
    requestBody
)
```

Upload:

```kotlin
apiService.uploadFile(filePart)
```

The exact MIME type and multipart field name must match the backend API contract.

For large uploads, consider progress reporting, cancellation, and background execution requirements.

# 🗁 File Download

Retrofit can retrieve binary responses using `ResponseBody`.

Example:

```kotlin
@GET("files/report.pdf")
suspend fun downloadFile(): Response<ResponseBody>
```

Save the response using streaming rather than loading the entire file into memory.

```kotlin
val response = apiService.downloadFile()

if (response.isSuccessful) {

    val body = response.body()
        ?: throw IOException("Empty response")

    destination.outputStream().use { output ->
        body.byteStream().use { input ->
            input.copyTo(output)
        }
    }
}
```

For large or long-running downloads, consider DownloadManager or an appropriate background-work architecture.

# 🗁 Network Caching

HTTP caching can reduce unnecessary network requests.

OkHttp supports disk-based caching.

Example:

```kotlin
val cache = Cache(
    directory = File(context.cacheDir, "http_cache"),
    maxSize = 10L * 1024 * 1024
)

val client = OkHttpClient.Builder()
    .cache(cache)
    .build()
```

The server's cache headers and client request directives determine whether a response can be cached and reused.

Caching must be designed carefully for authenticated and sensitive responses.

# 🗁 Network Connectivity Monitoring

Android provides `ConnectivityManager` for observing network connectivity information.

Example:

```kotlin
val connectivityManager =
    getSystemService(ConnectivityManager::class.java)

val activeNetwork =
    connectivityManager.activeNetwork

val capabilities =
    connectivityManager.getNetworkCapabilities(activeNetwork)

val hasInternetCapability =
    capabilities?.hasCapability(
        NetworkCapabilities.NET_CAPABILITY_INTERNET
    ) == true
```

This indicates whether the active network advertises Internet capability.

It does not guarantee that a particular backend server is reachable or that Internet access is currently functioning.

For ongoing monitoring, use `registerDefaultNetworkCallback()` and unregister the callback when it is no longer needed.

# 🗁 Network Callback

Example:

```kotlin
private val networkCallback =
    object : ConnectivityManager.NetworkCallback() {

        override fun onAvailable(network: Network) {
            Log.d("Network", "Network available")
        }

        override fun onLost(network: Network) {
            Log.d("Network", "Network lost")
        }
    }
```

Register:

```kotlin
connectivityManager.registerDefaultNetworkCallback(
    networkCallback
)
```

Unregister:

```kotlin
connectivityManager.unregisterNetworkCallback(
    networkCallback
)
```

Manage callback registration according to the component's lifecycle.

Do not assume that a network availability callback guarantees successful communication with a specific API endpoint.

# 🗁 Cleartext Traffic

Cleartext traffic refers to unencrypted communication such as ordinary HTTP.

Example:

```text
http://example.com/api
```

HTTPS is preferred for production applications.

For modern Android applications, cleartext traffic is generally restricted by default depending on the target SDK and network security configuration.

If an application has a specific development requirement for HTTP, configure the relevant network security policy deliberately.

Avoid enabling unrestricted cleartext traffic in production.

# 🗁 Network Security Configuration

Android allows applications to define network security policies through an XML resource.

Create:

```text
res/xml/network_security_config.xml
```

Example for a development-only domain:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>

    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">dev.example.com</domain>
    </domain-config>

</network-security-config>
```

Register it in the manifest:

```xml
<application
    android:networkSecurityConfig="@xml/network_security_config"
    ... />
```

Use a narrowly scoped development configuration.

Production environments should use secure HTTPS endpoints.

# 🗁 TLS Certificate Validation

TLS protects communication between an Android application and a server.

Certificate validation helps ensure that the application communicates with the intended server.

Never implement a permissive TrustManager that accepts every certificate.

Avoid:

* Trusting all certificates.
* Disabling hostname verification.
* Ignoring certificate errors.
* Shipping development certificates in production.
* Logging authentication headers.

Certificate pinning may be appropriate for some high-security applications, but it introduces certificate rotation and operational maintenance requirements.

# 🗁 Authentication

Many APIs require users to authenticate before accessing protected resources.

Common authentication mechanisms include:

* Session-based authentication.
* OAuth 2.0.
* OpenID Connect.
* Access tokens.
* Refresh tokens.
* API keys for suitable service-to-service or application integration scenarios.

Example Authorization header:

```http
Authorization: Bearer ACCESS_TOKEN
```

Access tokens should be handled carefully.

Recommended practices:

* Store tokens using an appropriate secure storage design.
* Avoid exposing tokens in logs.
* Use HTTPS.
* Implement token expiration handling.
* Refresh tokens according to the authentication protocol.
* Revoke sessions when users log out.
* Never treat an API key embedded in a mobile application as a secret that cannot be extracted.

# 🗁 WebSocket Communication

WebSockets provide persistent, bidirectional communication between a client and server.

They are useful for:

* Chat applications.
* Live notifications.
* Real-time dashboards.
* Multiplayer applications.
* Collaborative interfaces.

OkHttp supports WebSocket connections.

Example:

```kotlin
val request = Request.Builder()
    .url("wss://example.com/socket")
    .build()

val listener = object : WebSocketListener() {

    override fun onOpen(
        webSocket: WebSocket,
        response: Response
    ) {
        Log.d("WebSocket", "Connected")
    }

    override fun onMessage(
        webSocket: WebSocket,
        text: String
    ) {
        Log.d("WebSocket", "Message: $text")
    }

    override fun onFailure(
        webSocket: WebSocket,
        t: Throwable,
        response: Response?
    ) {
        Log.e("WebSocket", "Connection failed", t)
    }
}

val webSocket = client.newWebSocket(request, listener)
```

Close the connection when it is no longer required.

A production implementation should also manage reconnection, authentication, heartbeat behavior, and lifecycle ownership.

# 🗁 Networking and Background Work

Network operations may need to continue after the user leaves a screen.

Choose the execution model according to the requirement.

| Requirement | Suitable approach |
|---|---|
| Load screen data | ViewModel and coroutines |
| Observe live UI updates | Flow and lifecycle-aware collection |
| Deferrable reliable upload | WorkManager |
| Long-running user-visible transfer | Appropriate foreground service |
| Real-time communication | WebSocket with appropriate lifecycle management |

Do not assume an Activity remains alive while a network operation is running.

For persistent background work, use an appropriate background-work API.

# 🗁 Network Testing

Networking code should be tested independently from the UI.

Useful testing approaches include:

* Mock API responses.
* MockWebServer.
* Repository unit tests.
* ViewModel tests.
* Integration tests.
* Emulator network testing.
* Network throttling and failure simulation.

OkHttp MockWebServer can simulate HTTP responses during tests.

Dependency:

```kotlin
testImplementation("com.squareup.okhttp3:mockwebserver:<version>")
```

Example:

```kotlin
@Test
fun apiReturnsExpectedUser() = runTest {

    val server = MockWebServer()

    server.enqueue(
        MockResponse()
            .setResponseCode(200)
            .setBody(
                """
                {
                    "id": 1,
                    "name": "Muhammad",
                    "username": "muhammad",
                    "email": "user@example.com"
                }
                """.trimIndent()
            )
    )

    server.start()

    try {
        // Configure Retrofit using server.url("/").
        // Call the API and assert the returned data.
    } finally {
        server.shutdown()
    }
}
```

The test should configure Retrofit with the MockWebServer URL and use a converter compatible with the test response.

# 🗁 Common Networking Mistakes

**Mistake: Performing Network Requests on the Main Thread**

This can freeze the application.

Better approach:

* Use Retrofit suspend functions.
* Use appropriate coroutine dispatchers for blocking operations.
* Keep UI work on the main thread.

**Mistake: Ignoring HTTP Errors**

A successful network connection does not necessarily mean the API request succeeded.

Better approach:

* Check HTTP status codes.
* Handle error response bodies.
* Present appropriate UI states.

**Mistake: Creating a New HTTP Client for Every Request**

Repeated client creation can reduce connection reuse and increase overhead.

Better approach:

* Reuse a configured OkHttpClient instance.

**Mistake: Hardcoding Authentication Secrets**

Mobile application packages can be inspected.

Better approach:

* Use a suitable authentication flow.
* Keep private backend credentials on the server.
* Protect user tokens appropriately.

**Mistake: Assuming Network Availability Means API Availability**

A device can have an active network while the target server is unavailable.

Better approach:

* Handle connection failures.
* Apply request timeouts.
* Provide retry behavior when appropriate.

**Mistake: Loading Large Files into Memory**

This can cause excessive memory consumption.

Better approach:

* Stream file downloads and uploads.
* Use appropriate background execution.
* Report transfer progress.

**Mistake: Disabling Certificate Validation**

This weakens network security.

Better approach:

* Use standard TLS validation.
* Configure trusted certificates correctly.
* Never trust all certificates.

**Mistake: Ignoring Application Lifecycle**

A network request may finish after its screen is no longer active.

Better approach:

* Use ViewModel and lifecycle-aware collection.
* Cancel unnecessary work.
* Move persistent operations to suitable background mechanisms.

# 🗁 Networking Best Practices

* Use HTTPS for production APIs.
* Declare required manifest permissions.
* Prefer Retrofit with OkHttp for structured HTTP communication.
* Reuse HTTP client instances.
* Keep API operations outside UI components.
* Use repositories to organize data access.
* Use Kotlin coroutines for asynchronous operations.
* Represent loading, success, and error states explicitly.
* Handle HTTP and connection failures separately.
* Configure appropriate timeouts.
* Validate API responses.
* Protect authentication tokens.
* Avoid logging sensitive information.
* Stream large files.
* Use pagination for large datasets.
* Apply caching when appropriate.
* Test network behavior with mocked responses.
* Use WorkManager for suitable persistent background tasks.

# 🗁 Practical Exercises

**Exercise 1: HTTP GET Request**

* Create an Android project.
* Add Internet permission.
* Use HttpURLConnection or OkHttp.
* Request a public JSON API.
* Display the response in the application.

**Exercise 2: Retrofit Integration**

* Add Retrofit dependencies.
* Create a User data class.
* Define an API interface.
* Configure Retrofit.
* Retrieve users from a test API.

**Exercise 3: Query and Path Parameters**

* Create an endpoint using query parameters.
* Create another endpoint using path parameters.
* Retrieve data using both methods.
* Display the results.

**Exercise 4: POST Request**

* Create a request model.
* Implement a POST API method.
* Submit a user record.
* Handle the server response.

**Exercise 5: Loading and Error States**

* Create a ViewModel.
* Expose a StateFlow.
* Implement loading, success, and error states.
* Display each state in the UI.

**Exercise 6: Authentication**

* Implement a login API.
* Receive an access token.
* Attach the token to protected API requests.
* Handle unauthorized responses.
* Implement logout behavior.

**Exercise 7: File Upload and Download**

* Select a document using the system file picker.
* Upload it using a multipart API.
* Download a sample file.
* Save it using an appropriate storage mechanism.

**Exercise 8: Pagination**

* Retrieve a large collection of records.
* Implement page-based requests.
* Display results incrementally.
* Handle loading and error states.

**Exercise 9: Connectivity Monitoring**

* Register a network callback.
* Disable and enable network connectivity.
* Observe callback behavior.
* Test actual API requests while connectivity changes.

**Exercise 10: Mock API Testing**

* Configure MockWebServer.
* Simulate successful responses.
* Simulate HTTP errors.
* Simulate network failures.
* Verify repository and ViewModel behavior.

# 🗁 Useful ADB Commands

Check device connectivity:

```bash
adb shell dumpsys connectivity
```

Open a browser intent:

```bash
adb shell am start \
  -a android.intent.action.VIEW \
  -d "https://example.com"
```

Inspect application package information:

```bash
adb shell dumpsys package com.example.myapp
```

View application logs:

```bash
adb logcat
```

Clear application data for testing:

```bash
adb shell pm clear com.example.myapp
```

# 🗁 Official Documentation

* [Connect to the Network](https://developer.android.com/develop/connectivity/network-ops/connecting)
* [Network Operations](https://developer.android.com/develop/connectivity/network-ops)
* [Android Connectivity](https://developer.android.com/develop/connectivity)
* [OkHttp Documentation](https://square.github.io/okhttp/)
* [Retrofit Documentation](https://square.github.io/retrofit/)
* [Kotlin Coroutines on Android](https://developer.android.com/kotlin/coroutines)
* [Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)
* [Android Security Best Practices](https://developer.android.com/privacy-and-security/security-best-practices)
* [Android Paging](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
* [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
* [MockWebServer](https://github.com/square/okhttp/tree/master/mockwebserver)

# 🗁 Final Notes

Android networking connects mobile applications to backend systems and external services.

For maintainable applications, use a layered architecture with a clear separation between UI, ViewModel, repository, and API service responsibilities.

Retrofit and OkHttp provide a strong foundation for HTTP communication, while Kotlin coroutines and Flow help manage asynchronous data and UI state.

Prioritize secure communication, reliable error handling, efficient data transfer, and comprehensive testing.

The next topic is Android Permissions, which covers runtime permissions, permission groups, permission requests, restricted access, and modern Android permission management.
