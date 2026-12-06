# Android Intents

An Intent is a messaging object used by Android components to request an action from another application component.

Intents allow different parts of an Android application to communicate with each other and interact with external applications or system services.

They are commonly used to:

* Start an Activity.
* Start a Service.
* Deliver a broadcast message.
* Pass data between Activities.
* Open a web page.
* Share text, images, and files.
* Request system functionality.
* Launch external applications.
* Handle deep links and application navigation.

Understanding Intents is essential for building Android applications that communicate with the Android operating system and other applications.

# 🗁 What Is an Intent?

An Intent describes an operation that an application wants Android to perform.

It can contain:

* An action.
* A data URI.
* A MIME type.
* A category.
* Extra data.
* Component information.
* Flags.

Android uses this information to determine how the requested operation should be handled.

Example:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

startActivity(intent)
```

This Intent explicitly requests Android to launch `DetailsActivity`.

# 🗁 Intent Architecture

Android uses the Intent system to connect application components.

```mermaid
flowchart TD
    A["Application Component"]
    B["Intent"]
    C["Android System"]
    D["Target Component"]

    A --> B
    B --> C
    C --> D
```

The sending component creates an Intent and submits it through an appropriate Android API.

The Android system resolves the request and delivers it to the target component when permitted.

# 🗁 Types of Intents

Android primarily supports two types of Intents:

| Type | Description |
|---|---|
| Explicit Intent | Specifies the exact component to launch |
| Implicit Intent | Describes an action without specifying an exact component |

Both types are useful for different application requirements.

# 🗁 Explicit Intent

An explicit Intent identifies a specific application component.

It is commonly used for communication between components within the same application.

Example:

```kotlin
val intent = Intent(
    this,
    DetailsActivity::class.java
)

startActivity(intent)
```

Explanation:

* `this` provides the current Activity context.
* `DetailsActivity::class.java` identifies the target Activity.
* `startActivity()` requests Android to launch the Activity.

Explicit Intents are generally preferred for internal application navigation.

# 🗁 Create an Explicit Intent

Create a second Activity:

```kotlin
class DetailsActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_details)
    }
}
```

Declare it in `AndroidManifest.xml`:

```xml
<activity
    android:name=".DetailsActivity"
    android:exported="false" />
```

Start it from `MainActivity`:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

startActivity(intent)
```

The target Activity must be available to the application and correctly declared.

# 🗁 Implicit Intent

An implicit Intent specifies an action rather than a particular component.

Android searches for an installed application component capable of handling that request.

Common examples include:

* Opening a web page.
* Dialing a telephone number.
* Sending an email.
* Sharing text.
* Viewing an image.
* Opening a location in a map application.
* Selecting a document.

Example:

```kotlin
val intent = Intent(
    Intent.ACTION_VIEW,
    Uri.parse("https://developer.android.com")
)

startActivity(intent)
```

Android resolves the request to an application that can handle the web URL.

# 🗁 Explicit vs Implicit Intent

| Feature | Explicit Intent | Implicit Intent |
|---|---|---|
| Target | Specific component | Determined by Android |
| Component name | Required | Usually omitted |
| Typical use | Internal navigation | External actions and integrations |
| Resolution | Direct component targeting | Intent filter matching |
| Example | Open `DetailsActivity` | Open a web page |

# 🗁 Intent Actions

An Intent action describes what operation should be performed.

Android provides predefined action constants.

Common actions include:

| Action | Purpose |
|---|---|
| `ACTION_VIEW` | Display data |
| `ACTION_SEND` | Send data to another application |
| `ACTION_SENDTO` | Send data to a specified communication destination |
| `ACTION_DIAL` | Open the phone dialer |
| `ACTION_CALL` | Initiate a phone call, subject to permissions |
| `ACTION_PICK` | Select an item |
| `ACTION_GET_CONTENT` | Request content from another application |
| `ACTION_OPEN_DOCUMENT` | Open a document using the Storage Access Framework |
| `ACTION_CREATE_DOCUMENT` | Create a document |
| `ACTION_MAIN` | Identify a primary application entry point |

Actions are generally represented as strings, but Android provides constants to avoid manually writing their values.

# 🗁 ACTION_VIEW

`ACTION_VIEW` requests that Android display a particular piece of data.

Open a website:

```kotlin
val intent = Intent(
    Intent.ACTION_VIEW,
    Uri.parse("https://example.com")
)

startActivity(intent)
```

Open a map location:

```kotlin
val uri = Uri.parse("geo:23.8103,90.4125")

val intent = Intent(
    Intent.ACTION_VIEW,
    uri
)

startActivity(intent)
```

Open a telephone number in the dialer:

```kotlin
val intent = Intent(
    Intent.ACTION_DIAL,
    Uri.parse("tel:+8801700000000")
)

startActivity(intent)
```

`ACTION_DIAL` opens the dialer without immediately placing the call.

# 🗁 ACTION_SEND

`ACTION_SEND` is used to share content with another application.

Example: share text.

```kotlin
val intent = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(
        Intent.EXTRA_TEXT,
        "Learning Android development"
    )
}

startActivity(
    Intent.createChooser(intent, "Share using")
)
```

`Intent.createChooser()` displays a chooser interface so the user can select an appropriate application.

# 🗁 Share Text

A reusable function for sharing text:

```kotlin
fun shareText(text: String) {
    val intent = Intent(Intent.ACTION_SEND).apply {
        type = "text/plain"
        putExtra(Intent.EXTRA_TEXT, text)
    }

    startActivity(
        Intent.createChooser(intent, "Share text")
    )
}
```

This pattern is useful for sharing:

* Website links.
* Application descriptions.
* Messages.
* Article summaries.
* Product information.

# 🗁 Share Images

Android supports sharing images using content URIs.

Example:

```kotlin
val imageUri: Uri = /* URI from a supported content provider */

val intent = Intent(Intent.ACTION_SEND).apply {
    type = "image/jpeg"
    putExtra(Intent.EXTRA_STREAM, imageUri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
}

startActivity(
    Intent.createChooser(intent, "Share image")
)
```

The receiving application needs permission to read the shared URI.

Use a `content://` URI from an appropriate provider, such as `FileProvider`, rather than exposing a raw filesystem path.

# 🗁 Intent Data

An Intent can contain a URI representing the data involved in an operation.

Examples:

| URI | Purpose |
|---|---|
| `https://example.com` | Web address |
| `tel:+8801700000000` | Telephone number |
| `mailto:user@example.com` | Email address |
| `geo:23.8103,90.4125` | Geographic location |
| `content://...` | Content provider resource |
| `file://...` | File URI, generally unsuitable for sharing application files |

Example:

```kotlin
val uri = Uri.parse("https://developer.android.com")

val intent = Intent(Intent.ACTION_VIEW, uri)

startActivity(intent)
```

Use `Uri.parse()` to construct a URI from a string.

For untrusted input, validate the URI scheme and destination before performing sensitive operations.

# 🗁 Intent Extras

Intent extras allow components to exchange additional data.

Extras are stored in a `Bundle`.

Common supported values include:

* String.
* Integer.
* Boolean.
* Long.
* Float.
* Double.
* Parcelable objects.
* Serializable objects.
* Primitive arrays.
* String arrays.

Example:

```kotlin
val intent = Intent(this, DetailsActivity::class.java).apply {
    putExtra("username", "Alex")
    putExtra("user_id", 101)
    putExtra("is_active", true)
}

startActivity(intent)
```

Receive the extras:

```kotlin
val username = intent.getStringExtra("username")

val userId = intent.getIntExtra("user_id", 0)

val isActive = intent.getBooleanExtra("is_active", false)
```

Use meaningful keys and appropriate default values.

# 🗁 Parcelable Objects

`Parcelable` provides an Android-specific mechanism for transferring structured objects through Bundles and Intents.

Example:

```kotlin
@Parcelize
data class User(
    val id: Int,
    val name: String,
    val email: String
) : Parcelable
```

Required imports:

```kotlin
import android.os.Parcelable
import kotlinx.parcelize.Parcelize
```

The Parcelize plugin must be enabled in the application module.

Pass the object:

```kotlin
val user = User(
    id = 101,
    name = "Alex",
    email = "alex@example.com"
)

val intent = Intent(this, DetailsActivity::class.java)

intent.putExtra("user", user)

startActivity(intent)
```

Receive the object:

```kotlin
val user = if (Build.VERSION.SDK_INT >= 33) {
    intent.getParcelableExtra("user", User::class.java)
} else {
    @Suppress("DEPRECATION")
    intent.getParcelableExtra<User>("user")
}
```

Prefer `Parcelable` for Android component communication when appropriate.

# 🗁 Intent Categories

Intent categories provide additional information about the component that can handle an Intent.

An Intent can contain multiple categories.

Common categories include:

| Category | Purpose |
|---|---|
| `CATEGORY_DEFAULT` | Allows an Activity to be considered for ordinary implicit Intent resolution |
| `CATEGORY_LAUNCHER` | Identifies an Activity that can appear in the application launcher |
| `CATEGORY_BROWSABLE` | Allows matching components to be invoked from browser-based links |
| `CATEGORY_OPENABLE` | Indicates that a selected content item can be opened as a stream |

Example:

```kotlin
val intent = Intent(Intent.ACTION_VIEW).apply {
    data = Uri.parse("https://example.com")
    addCategory(Intent.CATEGORY_BROWSABLE)
}
```

Categories participate in Intent filter matching.

# 🗁 Intent Filters

An Intent filter declares the types of implicit Intents that an application component is capable of handling.

Intent filters are declared in `AndroidManifest.xml`.

A filter can specify:

* Actions.
* Categories.
* Data types.
* URI schemes.
* URI authorities.
* URI paths.

Example:

```xml
<activity
    android:name=".WebActivity"
    android:exported="true">

    <intent-filter>

        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />

        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="https" />

    </intent-filter>

</activity>
```

This declares that `WebActivity` can handle matching HTTPS view requests.

An Intent filter does not guarantee that the component will receive every request. Matching rules and Android's resolution behavior determine which component can handle an Intent.

# 🗁 Intent Resolution

When an implicit Intent is sent, Android searches for components whose Intent filters match its requested action, category, and data.

```mermaid
flowchart TD
    A["Application Creates Intent"]
    B["Android Intent Resolver"]
    C{"Matching Intent Filters?"}
    D["No Matching Component"]
    E["One Matching Component"]
    F["Multiple Matching Components"]
    G["Launch Component"]
    H["Show Application Chooser"]

    A --> B
    B --> C
    C -->|No| D
    C -->|One| E
    C -->|Multiple| F
    E --> G
    F --> H
    H --> G
```

Depending on the available handlers and resolution rules, Android may launch a suitable component directly or display a chooser.

# 🗁 AndroidManifest.xml and Intents

The application manifest declares Activities, Services, Receivers, and other application components.

Example:

```xml
<application
    android:allowBackup="true"
    android:label="@string/app_name"
    android:theme="@style/Theme.MyApp">

    <activity
        android:name=".DetailsActivity"
        android:exported="false" />

    <activity
        android:name=".MainActivity"
        android:exported="true">

        <intent-filter>

            <action android:name="android.intent.action.MAIN" />

            <category android:name="android.intent.category.LAUNCHER" />

        </intent-filter>

    </activity>

</application>
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `android:name` | Identifies the component class |
| `android:exported` | Controls whether other applications can launch the component |
| `android:permission` | Specifies a permission required to access the component |
| `android:launchMode` | Configures Activity launch behavior |

For applications targeting Android 12 or later, components containing Intent filters must explicitly declare `android:exported`.

# 🗁 Intent Flags

Intent flags modify how Android handles an Intent, particularly when launching Activities.

Common Activity flags include:

| Flag | Purpose |
|---|---|
| `FLAG_ACTIVITY_NEW_TASK` | Starts an Activity in a new or existing task according to task rules |
| `FLAG_ACTIVITY_CLEAR_TOP` | Clears Activities above an existing target Activity in the task |
| `FLAG_ACTIVITY_SINGLE_TOP` | Reuses the target Activity when it is already at the top |
| `FLAG_ACTIVITY_CLEAR_TASK` | Clears an existing task when used with `NEW_TASK` |
| `FLAG_ACTIVITY_NO_HISTORY` | Prevents the Activity from being retained in the task history |

Example:

```kotlin
val intent = Intent(this, MainActivity::class.java).apply {
    flags = Intent.FLAG_ACTIVITY_CLEAR_TOP or
            Intent.FLAG_ACTIVITY_SINGLE_TOP
}

startActivity(intent)
```

Flags should be selected according to the intended navigation behavior.

# 🗁 NEW_TASK Flag

`FLAG_ACTIVITY_NEW_TASK` requests that Android launch an Activity in a new task or reuse an existing task according to the system's task-management rules.

Example:

```kotlin
val intent = Intent(context, MainActivity::class.java).apply {
    addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
}

context.startActivity(intent)
```

This is commonly necessary when starting an Activity from a non-Activity context, such as an application context.

# 🗁 CLEAR_TOP Flag

`FLAG_ACTIVITY_CLEAR_TOP` removes Activities above an existing target Activity in the task.

Example:

```kotlin
val intent = Intent(this, HomeActivity::class.java).apply {
    addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
}

startActivity(intent)
```

The exact behavior also depends on the target Activity's launch mode and other flags.

# 🗁 Activity Result API

The Activity Result API provides a structured way to launch another Activity and receive its result.

Example:

```kotlin
private val detailsLauncher =
    registerForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->

        if (result.resultCode == RESULT_OK) {
            val message = result.data?.getStringExtra("message")
        }
    }
```

Launch another Activity:

```kotlin
val intent = Intent(this, DetailsActivity::class.java)

detailsLauncher.launch(intent)
```

Return a result:

```kotlin
val resultIntent = Intent().apply {
    putExtra("message", "Task completed")
}

setResult(RESULT_OK, resultIntent)

finish()
```

The Activity Result API is preferred over the deprecated `startActivityForResult()` and `onActivityResult()` pattern.

# 🗁 Open a Website

An application can use an implicit Intent to open a website.

Example:

```kotlin
val webpage = Uri.parse("https://developer.android.com")

val intent = Intent(
    Intent.ACTION_VIEW,
    webpage
)

try {
    startActivity(intent)
} catch (exception: ActivityNotFoundException) {
    Log.e("Intent", "No application can open this URL", exception)
}
```

The Android system resolves the URL to an appropriate installed application.

# 🗁 Open an Email Application

Use `ACTION_SENDTO` with a `mailto:` URI to request an email application.

Example:

```kotlin
val intent = Intent(
    Intent.ACTION_SENDTO,
    Uri.parse("mailto:support@example.com")
).apply {
    putExtra(Intent.EXTRA_SUBJECT, "Technical Support")
    putExtra(Intent.EXTRA_TEXT, "I need assistance.")
}

try {
    startActivity(intent)
} catch (exception: ActivityNotFoundException) {
    Log.e("Intent", "No email application available", exception)
}
```

`ACTION_SENDTO` with a `mailto:` URI is generally preferable when the intent is specifically to compose an email.

# 🗁 Open the Phone Dialer

Example:

```kotlin
val phoneNumber = "+8801700000000"

val intent = Intent(
    Intent.ACTION_DIAL,
    Uri.parse("tel:$phoneNumber")
)

startActivity(intent)
```

This opens the dialer with the number populated.

# 🗁 Make a Phone Call

`ACTION_CALL` requests that Android place a call directly.

It requires the `CALL_PHONE` permission.

Manifest declaration:

```xml
<uses-permission android:name="android.permission.CALL_PHONE" />
```

Example:

```kotlin
val intent = Intent(
    Intent.ACTION_CALL,
    Uri.parse("tel:+8801700000000")
)

startActivity(intent)
```

The application must obtain the required runtime permission before calling this operation.

For ordinary dialing workflows, prefer `ACTION_DIAL`, which does not require the application to place the call directly.

# 🗁 Select an Image

The Activity Result API provides contracts for selecting content.

Example:

```kotlin
private val imagePicker =
    registerForActivityResult(
        ActivityResultContracts.GetContent()
    ) { uri: Uri? ->

        uri?.let {
            // Display the selected image.
        }
    }
```

Launch the picker:

```kotlin
imagePicker.launch("image/*")
```

This requests image content from an appropriate content provider.

The returned URI should be treated as a content reference rather than a filesystem path.

# 🗁 Open a Document

The Storage Access Framework provides a user-controlled document selection interface.

Example:

```kotlin
private val documentPicker =
    registerForActivityResult(
        ActivityResultContracts.OpenDocument()
    ) { uri: Uri? ->

        uri?.let {
            // Read the selected document.
        }
    }
```

Launch the document picker:

```kotlin
documentPicker.launch(arrayOf("application/pdf"))
```

The application receives a URI representing the selected document.

If long-term access is required, consider taking persistable URI permissions when supported by the returned result.

# 🗁 Intent and Deep Links

A deep link allows users to open a specific location or screen inside an application through a URI.

For example:

```text
https://example.com/products/101
```

An application can declare an appropriate Intent filter to handle matching links.

Example:

```xml
<activity
    android:name=".ProductActivity"
    android:exported="true">

    <intent-filter>

        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />

        <category android:name="android.intent.category.BROWSABLE" />

        <data
            android:scheme="https"
            android:host="example.com"
            android:pathPrefix="/products" />

    </intent-filter>

</activity>
```

The Activity can inspect the incoming URI:

```kotlin
val uri = intent.data

val productId = uri?.lastPathSegment
```

Validate incoming URI values before using them to access application resources or perform operations.

For verified website-to-app associations, Android App Links provide additional domain verification.

# 🗁 PendingIntent

A `PendingIntent` allows another application or system service to execute a predefined Intent on behalf of the application that created it.

Common use cases include:

* Notifications.
* AlarmManager operations.
* App widgets.
* System-managed actions.

Example:

```kotlin
val intent = Intent(this, MainActivity::class.java)

val pendingIntent = PendingIntent.getActivity(
    this,
    100,
    intent,
    PendingIntent.FLAG_UPDATE_CURRENT or
        PendingIntent.FLAG_IMMUTABLE
)
```

A PendingIntent is a token that grants its holder the ability to perform the specified operation.

Use the appropriate mutability flag:

* `FLAG_IMMUTABLE` when the PendingIntent should not be modified by its holder.
* `FLAG_MUTABLE` only when modification is explicitly required.

For applications targeting Android 12 or later, explicitly specify the PendingIntent mutability behavior.

# 🗁 Intent and Broadcasts

An Intent can be used to send a broadcast message to registered BroadcastReceivers.

Example:

```kotlin
val intent = Intent("com.example.myapp.ACTION_REFRESH")

sendBroadcast(intent)
```

A receiver can listen for supported broadcast actions.

For application-internal communication, consider explicit broadcasts or other appropriate mechanisms rather than relying on unrestricted implicit broadcasts.

Broadcast behavior and registration requirements depend on the Android version and the type of broadcast.

# 🗁 Intent and Services

An Intent can request that Android start a Service.

Example:

```kotlin
val intent = Intent(this, MyService::class.java)

startService(intent)
```

For bound services:

```kotlin
bindService(
    intent,
    serviceConnection,
    Context.BIND_AUTO_CREATE
)
```

Modern Android versions impose restrictions on background service execution.

For deferrable background work, prefer WorkManager when its execution model matches the requirement.

Services and background execution are covered in the Android background work section.

# 🗁 Intent Security

Intents can cross application boundaries, so developers must handle them securely.

Important practices include:

* Prefer explicit Intents for internal component communication.
* Keep internal components non-exported.
* Validate incoming Intent actions and data.
* Validate all externally supplied extras.
* Avoid placing passwords, authentication tokens, or sensitive personal data in Intents.
* Do not assume that an incoming Intent is trustworthy.
* Use appropriate URI permission grants.
* Avoid mutable PendingIntents unless necessary.
* Use immutable PendingIntents by default.
* Restrict externally accessible components with appropriate permissions when needed.
* Validate deep links before processing them.

Example of validating an incoming URI:

```kotlin
val uri = intent.data

if (
    uri?.scheme == "https" &&
    uri.host == "example.com"
) {
    // Process an expected URL.
} else {
    // Reject unexpected input.
}
```

Validation should match the application's actual requirements rather than relying on a single superficial check.

# 🗁 Common Intent Errors

# 🗁 ActivityNotFoundException

**Problem:** Android cannot find an application component capable of handling the requested Intent.

**Possible causes:**

* No application supports the requested action.
* Incorrect URI scheme.
* Invalid target Activity.
* Missing component declaration.
* Incorrect Intent filter.

**Solution:**

* Verify the Intent configuration.
* Confirm that the target component exists.
* Check the manifest.
* Handle `ActivityNotFoundException` where appropriate.

# 🗁 SecurityException

**Problem:** Android rejects an operation because the application lacks the required permission or access.

**Possible causes:**

* Missing runtime permission.
* Protected component.
* Incorrect exported configuration.
* Missing URI permission grant.
* Insufficient access to a system resource.

**Solution:**

* Inspect the exception.
* Verify manifest permissions.
* Request runtime permissions when necessary.
* Check component accessibility.
* Grant appropriate URI permissions.

# 🗁 Missing Intent Extras

**Problem:** The receiving component does not receive the expected data.

**Possible causes:**

* Incorrect extra key.
* Missing `putExtra()`.
* Incorrect data type.
* Incorrect default value.
* Unexpected launch path.

**Solution:**

* Use consistent keys.
* Validate incoming values.
* Handle missing extras.
* Use appropriate typed retrieval methods.

# 🗁 Incorrect Intent Filter

**Problem:** An Activity does not appear when Android resolves an implicit Intent.

**Possible causes:**

* Incorrect action.
* Missing category.
* Incorrect URI scheme.
* Incorrect host or path.
* Incorrect MIME type.
* Component not exported when external access is required.

**Solution:**

* Verify action matching.
* Check categories.
* Inspect URI data.
* Verify `android:exported`.
* Test the Intent using Android debugging tools.

# 🗁 Intent Best Practices

* Use explicit Intents for internal application navigation.
* Use implicit Intents for appropriate external actions.
* Prefer Android's predefined action constants.
* Use meaningful extra keys.
* Keep Intent extras small.
* Use Parcelable for structured Android data transfer.
* Use Activity Result APIs for result handling.
* Validate externally supplied data.
* Handle missing Intent handlers.
* Avoid exposing unnecessary components.
* Use content URIs for sharing files.
* Apply URI permission grants when needed.
* Prefer immutable PendingIntents.
* Validate deep links and App Links.
* Avoid transmitting sensitive information through Intents.

# 🗁 Practical Exercises

**Exercise 1: Explicit Intent**

* Create `MainActivity`.
* Create `DetailsActivity`.
* Add a button to the main screen.
* Open the details screen using an explicit Intent.
* Test Back navigation.

**Exercise 2: Pass Data Between Activities**

* Add a username input field.
* Read the entered value.
* Pass the value through an Intent extra.
* Display it in the receiving Activity.

**Exercise 3: Implicit Intent**

* Open a website using `ACTION_VIEW`.
* Open a telephone number using `ACTION_DIAL`.
* Open an email application using `ACTION_SENDTO`.
* Test the behavior on an Android device.

**Exercise 4: Share Content**

* Create a share button.
* Share plain text using `ACTION_SEND`.
* Display the Android application chooser.
* Test sharing with multiple applications.

**Exercise 5: Activity Result API**

* Create two Activities.
* Launch the second Activity using `StartActivityForResult`.
* Return a result using `setResult()`.
* Receive the result using the registered callback.

**Exercise 6: Document Picker**

* Use `ActivityResultContracts.OpenDocument`.
* Select a PDF document.
* Receive its content URI.
* Display the selected document name.

**Exercise 7: Deep Links**

* Create a deep-link Intent filter.
* Configure an HTTPS URI.
* Launch the application using a matching URL.
* Validate the incoming URI.
* Display the relevant screen.

**Exercise 8: PendingIntent**

* Create a PendingIntent.
* Configure a notification action.
* Open a specific Activity when the notification is selected.
* Test the behavior on a modern Android version.

# 🗁 Official Documentation

* [Intents and Intent Filters](https://developer.android.com/guide/components/intents-filters)
* [Intent Reference](https://developer.android.com/reference/android/content/Intent)
* [Tasks and Back Stack](https://developer.android.com/guide/components/activities/tasks-and-back-stack)
* [Activity Result APIs](https://developer.android.com/training/basics/intents/result)
* [Sharing Simple Data](https://developer.android.com/training/sharing/send)
* [Sharing Files](https://developer.android.com/training/secure-file-sharing)
* [Storage Access Framework](https://developer.android.com/guide/topics/providers/document-provider)
* [Android App Links](https://developer.android.com/training/app-links)
* [PendingIntent Reference](https://developer.android.com/reference/android/app/PendingIntent)
* [Broadcasts Overview](https://developer.android.com/develop/background-work/background-tasks/broadcasts)

# 🗁 Final Notes

Intents are one of the most important communication mechanisms in Android development.

They connect Activities, Services, BroadcastReceivers, and external applications through a consistent messaging model.

Understanding explicit and implicit Intents, actions, categories, data URIs, extras, filters, flags, PendingIntents, and deep links provides the foundation for building integrated Android applications.

The next topic is Views and Layouts, which explains how to construct Android user interfaces using the traditional View system.
