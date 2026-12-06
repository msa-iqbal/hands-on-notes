# Android Notifications

Android notifications allow applications to communicate important information to users outside the application's active interface.

Notifications can inform users about:

* New messages.
* Important updates.
* Background task completion.
* Download progress.
* Scheduled reminders.
* Account activity.
* System-related events.
* Promotional information when users have opted in.

Android provides a flexible notification framework that supports notification channels, actions, expandable layouts, custom content, grouping, and different presentation styles.

This document covers Android notification fundamentals, notification channels, notification permissions, notification builders, PendingIntent, notification actions, progress notifications, foreground-service notifications, push notifications, and best practices.

# 🗁 Understanding Android Notifications

A notification is a message displayed by Android outside the application's normal user interface.

Notifications can appear in:

* The notification shade.
* The lock screen.
* Heads-up notification banners.
* Notification badges.
* Wearable devices.
* Other connected system interfaces.

The system controls how notifications are presented according to user settings, device configuration, notification importance, and Android version.

# 🗁 Notification Architecture

A typical notification workflow involves several components.

```mermaid id="n6q3tx"
flowchart TD
    A["Application Event"] --> B["Notification Manager"]
    B --> C["Notification Builder"]
    C --> D["Notification Channel"]
    D --> E["Android Notification System"]
    E --> F["Notification Shade"]
    E --> G["Heads-Up Notification"]
    E --> H["Lock Screen"]
    F --> I["User Interaction"]
    G --> I
    H --> I
    I --> J["PendingIntent Action"]
    J --> K["Application Activity or Service"]
```

Important components:

| Component | Responsibility |
|---|---|
| Notification | Contains notification content and behavior |
| NotificationManager | Publishes and manages notifications |
| NotificationChannel | Defines notification behavior and importance |
| NotificationCompat | Provides compatibility APIs |
| PendingIntent | Allows the system to execute an application-defined action |
| NotificationPermission | Controls notification authorization on supported Android versions |

# 🗁 Notification Dependencies

For modern Android applications, AndroidX Core provides compatibility notification APIs.

Add:

```kotlin
dependencies {
    implementation("androidx.core:core-ktx:<version>")
}
```

Use a stable version compatible with the project.

# 🗁 Notification Permission

Android 13 introduced the `POST_NOTIFICATIONS` runtime permission for applications targeting Android 13 or later.

Declare it in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

For applications running on supported Android versions, request permission before posting ordinary notifications when required.

Example:

```kotlin
private val requestNotificationPermission =
    registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { isGranted ->

        if (isGranted) {
            showNotification()
        } else {
            // Handle notification permission denial.
        }
    }
```

Launch the request:

```kotlin
private fun requestNotificationAccess() {
    if (
        Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU
    ) {
        requestNotificationPermission.launch(
            Manifest.permission.POST_NOTIFICATIONS
        )
    } else {
        showNotification()
    }
}
```

Required imports:

```kotlin
import android.Manifest
import android.os.Build
import androidx.activity.result.contract.ActivityResultContracts
```

For production applications, also check whether notification permission is already granted before requesting it.

# 🗁 Checking Notification Permission

Use `NotificationManagerCompat` to check whether notifications are enabled for the application.

Example:

```kotlin
val notificationsEnabled =
    NotificationManagerCompat
        .from(context)
        .areNotificationsEnabled()
```

This checks the application's overall notification setting.

Individual notification channels may also be disabled by the user.

# 🗁 Notification Channels

Android 8.0 introduced notification channels.

A notification channel groups notifications with similar purposes and allows users to control their behavior independently.

Examples:

| Channel | Purpose |
|---|---|
| Messages | Incoming messages |
| Reminders | Scheduled reminders |
| Downloads | Download status |
| Updates | Application updates |
| Promotions | Promotional notifications |

Applications targeting Android 8.0 or later must assign notifications to a channel.

# 🗁 Creating a Notification Channel

Create a channel using `NotificationChannel`.

Example:

```kotlin
fun createNotificationChannel(context: Context) {

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {

        val channel = NotificationChannel(
            "general_channel",
            "General Notifications",
            NotificationManager.IMPORTANCE_DEFAULT
        ).apply {

            description = "General application notifications"
        }

        val notificationManager =
            context.getSystemService(
                NotificationManager::class.java
            )

        notificationManager.createNotificationChannel(channel)
    }
}
```

Notification channels should be created before posting notifications that use them.

Creating an existing channel again with the same ID does not reset user-controlled settings.

# 🗁 Notification Channel Importance

Importance determines the initial interruption behavior of a channel.

| Importance | Behavior |
|---|---|
| `IMPORTANCE_NONE` | Notifications are disabled |
| `IMPORTANCE_MIN` | Very low visibility |
| `IMPORTANCE_LOW` | No sound or visual interruption by default |
| `IMPORTANCE_DEFAULT` | Normal notification behavior |
| `IMPORTANCE_HIGH` | More interruptive behavior, potentially including heads-up presentation |

The final behavior also depends on user settings and system policy.

Do not use high importance for notifications that do not require immediate attention.

# 🗁 Creating a Basic Notification

Use `NotificationCompat.Builder` to construct notifications.

Example:

```kotlin
fun showNotification(context: Context) {

    val notification = NotificationCompat.Builder(
        context,
        "general_channel"
    )
        .setSmallIcon(R.drawable.ic_notification)
        .setContentTitle("Welcome")
        .setContentText("Your application is ready.")
        .setPriority(NotificationCompat.PRIORITY_DEFAULT)
        .setAutoCancel(true)
        .build()

    NotificationManagerCompat
        .from(context)
        .notify(1001, notification)
}
```

The small icon is required.

Use an appropriate monochrome notification icon rather than a full-color application launcher icon.

On Android 8.0 and later, the channel's importance controls interruption behavior.

# 🗁 Notification Manager

`NotificationManagerCompat` provides APIs for publishing and managing notifications.

Example:

```kotlin
val notificationManager =
    NotificationManagerCompat.from(context)

notificationManager.notify(
    1001,
    notification
)
```

The notification ID identifies the notification.

Publishing another notification with the same ID generally updates the existing notification rather than creating a separate entry.

# 🗁 Notification ID

A notification ID is an integer used to identify a notification.

Example:

```kotlin
notificationManager.notify(1001, notification)
```

Use stable IDs when notifications represent persistent application events.

For example:

```kotlin
const val DOWNLOAD_NOTIFICATION_ID = 2001
const val MESSAGE_NOTIFICATION_ID = 2002
const val REMINDER_NOTIFICATION_ID = 2003
```

Avoid unintentionally reusing the same ID for unrelated notifications.

# 🗁 Opening an Activity from a Notification

A notification can open an application screen when the user taps it.

Use `PendingIntent`.

Example:

```kotlin
val intent = Intent(
    context,
    MainActivity::class.java
).apply {
    flags = Intent.FLAG_ACTIVITY_NEW_TASK or
        Intent.FLAG_ACTIVITY_CLEAR_TOP
}

val pendingIntent = PendingIntent.getActivity(
    context,
    0,
    intent,
    PendingIntent.FLAG_UPDATE_CURRENT or
        PendingIntent.FLAG_IMMUTABLE
)
```

Attach it to the notification:

```kotlin
val notification = NotificationCompat.Builder(
    context,
    "general_channel"
)
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("New Message")
    .setContentText("You have received a new message.")
    .setContentIntent(pendingIntent)
    .setAutoCancel(true)
    .build()
```

A `PendingIntent` allows the system to perform an operation on behalf of the application.

# 🗁 Understanding PendingIntent

`PendingIntent` represents a future action that another application or the Android system can execute.

Common types:

| Method | Purpose |
|---|---|
| `getActivity()` | Opens an Activity |
| `getService()` | Starts or communicates with a Service |
| `getBroadcast()` | Sends a broadcast |
| `getForegroundService()` | Starts a foreground service |

Important flags:

| Flag | Purpose |
|---|---|
| `FLAG_UPDATE_CURRENT` | Updates an existing PendingIntent with new extras |
| `FLAG_CANCEL_CURRENT` | Cancels an existing matching PendingIntent and creates a new one |
| `FLAG_IMMUTABLE` | Prevents the sender from modifying its contents |
| `FLAG_MUTABLE` | Allows the sender to modify permitted parts of the PendingIntent |

Use immutable PendingIntents unless mutability is genuinely required by the feature or platform API.

# 🗁 Notification Actions

Notifications can include action buttons.

Examples:

* Reply.
* Mark as read.
* Open.
* Cancel download.
* Accept.
* Reject.

Create an action:

```kotlin
val actionIntent = Intent(
    context,
    NotificationActionReceiver::class.java
).apply {
    action = "ACTION_MARK_READ"
}

val actionPendingIntent = PendingIntent.getBroadcast(
    context,
    1,
    actionIntent,
    PendingIntent.FLAG_UPDATE_CURRENT or
        PendingIntent.FLAG_IMMUTABLE
)
```

Add it to the notification:

```kotlin
val notification = NotificationCompat.Builder(
    context,
    "general_channel"
)
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("New Message")
    .setContentText("You have received a new message.")
    .addAction(
        R.drawable.ic_check,
        "Mark as Read",
        actionPendingIntent
    )
    .build()
```

# 🗁 Broadcast Receiver for Notification Actions

A broadcast receiver can handle notification actions.

Example:

```kotlin
class NotificationActionReceiver : BroadcastReceiver() {

    override fun onReceive(
        context: Context,
        intent: Intent
    ) {

        when (intent.action) {

            "ACTION_MARK_READ" -> {
                // Mark the message as read.
            }
        }
    }
}
```

Register a receiver in the manifest when using a manifest-declared receiver:

```xml
<receiver
    android:name=".NotificationActionReceiver"
    android:exported="false" />
```

Use explicit intents and avoid exposing internal notification actions to other applications unnecessarily.

# 🗁 Big Text Notifications

Big text notifications display longer messages when expanded.

Example:

```kotlin
val notification = NotificationCompat.Builder(
    context,
    "general_channel"
)
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("Application Update")
    .setContentText("A new version is available.")
    .setStyle(
        NotificationCompat.BigTextStyle()
            .bigText(
                "A new application version is available. " +
                    "Update now to receive the latest improvements."
            )
    )
    .build()
```

Use expanded notification styles when additional information genuinely helps the user.

# 🗁 Big Picture Notifications

Big picture notifications display a larger image when expanded.

Example:

```kotlin
val bitmap = BitmapFactory.decodeResource(
    context.resources,
    R.drawable.sample_image
)

val notification = NotificationCompat.Builder(
    context,
    "general_channel"
)
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("New Photo")
    .setContentText("A new photo is available.")
    .setStyle(
        NotificationCompat.BigPictureStyle()
            .bigPicture(bitmap)
    )
    .build()
```

Avoid loading large images synchronously on the main thread.

# 🗁 Inbox Style Notifications

Inbox style notifications are useful for displaying multiple related messages.

Example:

```kotlin
val notification = NotificationCompat.Builder(
    context,
    "messages_channel"
)
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("New Messages")
    .setContentText("You have received several messages.")
    .setStyle(
        NotificationCompat.InboxStyle()
            .addLine("Alice: Hello!")
            .addLine("Bob: Are you available?")
            .addLine("Charlie: Meeting at 3 PM")
            .setSummaryText("3 new messages")
    )
    .build()
```

# 🗁 Progress Notifications

Notifications can display progress for long-running operations.

Example:

```kotlin
val notification = NotificationCompat.Builder(
    context,
    "downloads_channel"
)
    .setSmallIcon(R.drawable.ic_download)
    .setContentTitle("Downloading File")
    .setContentText("Download in progress")
    .setProgress(100, 45, false)
    .setOngoing(true)
    .build()
```

Update the notification:

```kotlin
notificationManager.notify(
    DOWNLOAD_NOTIFICATION_ID,
    updatedNotification
)
```

For indeterminate progress:

```kotlin
.setProgress(0, 0, true)
```

Remove or update the notification when the operation finishes.

# 🗁 Grouping Notifications

Notification groups help organize multiple related notifications.

Examples:

* Multiple messages from one conversation.
* Several download notifications.
* Multiple account alerts.

Create a group key:

```kotlin
const val MESSAGE_GROUP = "message_group"
```

Attach the group key:

```kotlin
val notification = NotificationCompat.Builder(
    context,
    "messages_channel"
)
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("New Message")
    .setContentText("Alice sent a message.")
    .setGroup(MESSAGE_GROUP)
    .build()
```

A group summary notification can represent the collection of grouped notifications.

# 🗁 Cancelling Notifications

Cancel a specific notification:

```kotlin
notificationManager.cancel(1001)
```

Cancel all notifications belonging to the application:

```kotlin
notificationManager.cancelAll()
```

Cancel notifications when their related task or event is no longer relevant.

# 🗁 Auto-Cancel Notifications

A notification can be dismissed automatically after the user taps it.

Example:

```kotlin
.setAutoCancel(true)
```

This is useful for notifications that open a screen and no longer need to remain in the notification shade.

For ongoing operations, such as active downloads, do not automatically remove the notification while the operation is still running.

# 🗁 Notification Sound and Vibration

Notification channels control sound and vibration behavior on modern Android versions.

Example:

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {

    val channel = NotificationChannel(
        "messages_channel",
        "Messages",
        NotificationManager.IMPORTANCE_HIGH
    ).apply {

        description = "Message notifications"

        enableVibration(true)
    }

    notificationManager.createNotificationChannel(channel)
}
```

Users can modify channel settings.

Applications should respect those choices rather than repeatedly recreating channels to override user preferences.

# 🗁 Notification Badges

Android supports notification dots or badges on application launcher icons, depending on the launcher and device settings.

Example:

```kotlin
val channel = NotificationChannel(
    "messages_channel",
    "Messages",
    NotificationManager.IMPORTANCE_DEFAULT
).apply {
    setShowBadge(true)
}
```

Notification badges are controlled by system and launcher behavior.

# 🗁 Lock Screen Notifications

Notifications can appear on the lock screen.

However, applications should avoid exposing sensitive information.

Example:

```kotlin
val notification = NotificationCompat.Builder(
    context,
    "messages_channel"
)
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("New Message")
    .setContentText("You have received a private message.")
    .setVisibility(NotificationCompat.VISIBILITY_PRIVATE)
    .build()
```

Visibility options:

| Option | Behavior |
|---|---|
| `VISIBILITY_PUBLIC` | Content may be shown publicly |
| `VISIBILITY_PRIVATE` | Sensitive content can be hidden |
| `VISIBILITY_SECRET` | Notification is hidden from secure lock screens |

Use private or secret visibility for sensitive content when appropriate.

# 🗁 Custom Notification Layouts

Android supports custom notification layouts through `RemoteViews`.

Custom layouts can provide a specific presentation, but they have system restrictions and are more complex than standard notification styles.

Prefer standard notification templates unless a custom layout provides a genuine usability benefit.

# 🗁 Notification Channels for Different Features

Applications should use separate channels when users need independent control over different notification categories.

Example:

```kotlin
fun createChannels(context: Context) {

    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {

        val channels = listOf(

            NotificationChannel(
                "messages_channel",
                "Messages",
                NotificationManager.IMPORTANCE_HIGH
            ),

            NotificationChannel(
                "reminders_channel",
                "Reminders",
                NotificationManager.IMPORTANCE_DEFAULT
            ),

            NotificationChannel(
                "downloads_channel",
                "Downloads",
                NotificationManager.IMPORTANCE_LOW
            )
        )

        val manager =
            context.getSystemService(
                NotificationManager::class.java
            )

        manager.createNotificationChannels(channels)
    }
}
```

Create channels with clear names and descriptions.

# 🗁 Notification Deep Links

A notification can navigate directly to a particular screen or content item.

For example:

```text
Notification
    |
    v
Open Conversation
    |
    v
Conversation ID = 105
    |
    v
Display Conversation Details
```

Use an explicit intent with appropriate extras or a properly configured navigation deep link.

Example:

```kotlin
val intent = Intent(
    context,
    ConversationActivity::class.java
).apply {
    putExtra("conversation_id", 105)
}

val pendingIntent = PendingIntent.getActivity(
    context,
    105,
    intent,
    PendingIntent.FLAG_UPDATE_CURRENT or
        PendingIntent.FLAG_IMMUTABLE
)
```

Validate the destination data before displaying sensitive content.

# 🗁 Direct Reply Notifications

Messaging applications can support inline replies through `RemoteInput`.

Example:

```kotlin
val remoteInput = RemoteInput.Builder("reply_text")
    .setLabel("Type your reply")
    .build()
```

Create an action:

```kotlin
val replyIntent = Intent(
    context,
    ReplyReceiver::class.java
)

val replyPendingIntent = PendingIntent.getBroadcast(
    context,
    10,
    replyIntent,
    PendingIntent.FLAG_UPDATE_CURRENT or
        PendingIntent.FLAG_MUTABLE
)

val replyAction = NotificationCompat.Action.Builder(
    R.drawable.ic_reply,
    "Reply",
    replyPendingIntent
)
    .addRemoteInput(remoteInput)
    .build()
```

Mutable PendingIntent is necessary for this RemoteInput workflow because the system must attach the user's reply.

The receiver should retrieve the reply through `RemoteInput.getResultsFromIntent()` and validate the input before processing it.

# 🗁 Notification Listener Access

Android provides notification listener services for applications that need access to notifications posted by other applications.

This is a highly sensitive capability.

It may be used by:

* Notification management tools.
* Wearable integrations.
* Certain accessibility-related utilities.
* Notification synchronization applications.

Users must explicitly grant notification access through system settings.

Do not use notification listener access when ordinary notification functionality is sufficient.

# 🗁 Push Notifications

Push notifications allow backend services to send notifications to Android applications.

Firebase Cloud Messaging (FCM) is a commonly used push messaging platform.

A typical architecture:

```mermaid id="bq3s8j"
flowchart TD
    A["Backend Server"] --> B["Firebase Cloud Messaging"]
    B --> C["Android Device"]
    C --> D["Firebase Messaging Service"]
    D --> E["Application Logic"]
    E --> F["Notification Manager"]
    F --> G["Display Notification"]
```

FCM can deliver messages to devices through Google's messaging infrastructure.

# 🗁 Firebase Cloud Messaging

Firebase Cloud Messaging supports:

* Notification messages.
* Data messages.
* Topic messaging.
* Device-token messaging.
* Background message delivery.
* Push-based application updates.

The backend generally sends messages through the FCM server-side APIs using appropriate credentials.

Never embed Firebase service-account private keys in an Android application.

# 🗁 Firebase Messaging Dependency

Add the Firebase Messaging dependency using the Firebase Android BoM.

Example:

```kotlin
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:<version>"))

    implementation("com.google.firebase:firebase-messaging")
}
```

Configure Firebase according to the official Firebase Android setup documentation.

# 🗁 Firebase Messaging Service

Create a service extending `FirebaseMessagingService`.

Example:

```kotlin
class MyFirebaseMessagingService : FirebaseMessagingService() {

    override fun onNewToken(token: String) {
        super.onNewToken(token)

        // Send the updated token to your backend.
    }

    override fun onMessageReceived(message: RemoteMessage) {
        super.onMessageReceived(message)

        val title = message.data["title"] ?: "New Message"
        val body = message.data["body"] ?: "You have an update."

        // Process the message.
        // Display a notification when appropriate.
    }
}
```

Declare the service:

```xml
<service
    android:name=".MyFirebaseMessagingService"
    android:exported="false">

    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>

</service>
```

# 🗁 FCM Device Tokens

FCM uses registration tokens to identify application instances.

Retrieve a token:

```kotlin
FirebaseMessaging.getInstance().token
    .addOnCompleteListener { task ->

        if (!task.isSuccessful) {
            return@addOnCompleteListener
        }

        val token = task.result

        Log.d("FCM", "Token retrieved")
    }
```

A token can change over time.

Applications should implement `onNewToken()` and update the backend when a new token is issued.

Avoid publishing device tokens in public logs or source repositories.

# 🗁 Notification Messages and Data Messages

FCM supports different message payload types.

**Notification message**

Designed primarily to display notification content.

**Data message**

Contains application-defined key-value data for application processing.

Example data payload:

```json
{
  "data": {
    "type": "message",
    "conversation_id": "105",
    "title": "New Message",
    "body": "You have received a message."
  }
}
```

The application can use the data to determine which screen or notification to display.

Message delivery behavior depends on the application's foreground/background state and the message type.

# 🗁 Handling FCM Notifications in Foreground and Background

When the application is in the foreground, `onMessageReceived()` is commonly used to process incoming messages.

For background notification messages, Android and FCM may display the notification automatically.

Data-only messages require application-side processing when delivered.

However, background delivery is subject to Android execution limits, FCM priority rules, device conditions, and message delivery policies.

Do not assume every message will be delivered immediately.

# 🗁 Notification and Background Work Integration

Notifications can inform users about the status of background operations.

Example workflow:

1. User starts a file download.
2. Application schedules background work.
3. Worker performs the download.
4. Application updates a progress notification.
5. Download finishes.
6. Application updates the notification with a completion message.

```mermaid id="5xg8qn"
sequenceDiagram
    participant U as User
    participant A as Android App
    participant W as WorkManager
    participant N as Notification Manager

    U->>A: Start Download
    A->>W: Enqueue Worker
    W->>N: Show Progress
    W->>W: Download File
    W->>N: Update Progress
    W->>N: Show Completion
    N-->>U: Display Notification
```

For long-running user-visible transfers, select the appropriate execution mechanism and follow current foreground-service requirements.

# 🗁 Notification Testing

Test notifications across multiple Android versions and system configurations.

Important test cases:

* Notification permission granted.
* Notification permission denied.
* Notifications disabled in application settings.
* Notification channel disabled.
* Notification sound disabled.
* Lock screen privacy enabled.
* Notification action tapped.
* Multiple notifications grouped.
* Notification dismissed.
* Application process terminated.
* Push notification received in foreground.
* Push notification received in background.

Also test different device manufacturers because notification presentation can vary.

# 🗁 Debugging Notifications

Useful ADB commands:

Inspect notification service information:

```bash
adb shell dumpsys notification
```

Inspect application package information:

```bash
adb shell dumpsys package com.example.myapp
```

Clear application data:

```bash
adb shell pm clear com.example.myapp
```

View logs:

```bash
adb logcat
```

These commands help investigate notification delivery, permission state, channels, and application behavior.

# 🗁 Common Notification Mistakes

**Mistake: Forgetting to Create Notification Channels**

Applications targeting Android 8.0 and later need channels for notifications.

Better approach:

* Create channels before publishing notifications.

**Mistake: Ignoring Notification Permission**

Applications targeting Android 13 or later must account for notification runtime authorization.

Better approach:

* Check permission status and request access when appropriate.

**Mistake: Using the Wrong Notification Importance**

Unnecessary high-importance notifications interrupt users.

Better approach:

* Assign importance according to the actual urgency of each channel.

**Mistake: Missing Small Notification Icon**

Notifications require a suitable small icon.

Better approach:

* Provide a valid monochrome notification icon.

**Mistake: Using Mutable PendingIntent Without a Reason**

Mutable PendingIntents can introduce security risks when configured incorrectly.

Better approach:

* Prefer immutable PendingIntents.
* Use mutable PendingIntents only when required, such as inline RemoteInput.

**Mistake: Displaying Sensitive Information on the Lock Screen**

Private messages and account details may be exposed.

Better approach:

* Use appropriate notification visibility and privacy settings.

**Mistake: Creating Too Many Notifications**

Excessive notifications reduce user trust.

Better approach:

* Group related notifications.
* Update existing notifications.
* Allow users to control notification categories.

**Mistake: Assuming FCM Messages Are Always Delivered Immediately**

Push delivery can be affected by device state and platform policies.

Better approach:

* Design applications to synchronize important information when they next become active.

# 🗁 Notification Best Practices

* Use clear notification titles and descriptions.
* Create meaningful notification channels.
* Request notification permission in context.
* Respect user-controlled channel settings.
* Use appropriate importance levels.
* Provide a valid small icon.
* Use explicit PendingIntents.
* Prefer immutable PendingIntents.
* Validate notification action input.
* Protect sensitive lock-screen content.
* Group related notifications.
* Update ongoing notifications instead of creating duplicates.
* Remove obsolete notifications.
* Avoid excessive notifications.
* Handle FCM token changes.
* Never expose backend service credentials in the application.
* Test foreground and background delivery behavior.

# 🗁 Practical Exercises

**Exercise 1: Basic Notification**

* Create a notification channel.
* Build a notification.
* Display a notification.
* Dismiss it using auto-cancel.

**Exercise 2: Notification Permission**

* Declare `POST_NOTIFICATIONS`.
* Request authorization on Android 13 and later.
* Handle permission denial.
* Check whether notifications are enabled.

**Exercise 3: Notification Actions**

* Create an action button.
* Implement a BroadcastReceiver.
* Handle the action.
* Update the notification.

**Exercise 4: Notification Deep Link**

* Create a notification.
* Attach a PendingIntent.
* Open a specific application screen.
* Pass a content identifier.

**Exercise 5: Progress Notification**

* Create a simulated download.
* Display progress.
* Update notification progress.
* Show completion.

**Exercise 6: Notification Grouping**

* Create multiple message notifications.
* Assign a group key.
* Create a group summary.
* Test grouped presentation.

**Exercise 7: Custom Notification Styles**

* Implement BigTextStyle.
* Implement BigPictureStyle.
* Implement InboxStyle.
* Compare expanded notification layouts.

**Exercise 8: Firebase Cloud Messaging**

* Configure Firebase.
* Add Firebase Messaging.
* Retrieve an FCM token.
* Implement a FirebaseMessagingService.
* Process incoming messages.

**Exercise 9: Inline Reply**

* Implement RemoteInput.
* Add a reply action.
* Retrieve the user's reply.
* Process the message.

**Exercise 10: Notification and WorkManager**

* Schedule a background task.
* Display task progress.
* Update the notification.
* Display completion status.

# 🗁 Official Documentation

* [Notifications Overview](https://developer.android.com/develop/ui/views/notifications)
* [Create a Notification](https://developer.android.com/develop/ui/views/notifications/build-notification)
* [Notification Channels](https://developer.android.com/develop/ui/views/notifications/channels)
* [Notification Runtime Permission](https://developer.android.com/develop/ui/views/notifications/notification-permission)
* [Notification Actions](https://developer.android.com/develop/ui/views/notifications/build-notification#Actions)
* [PendingIntent](https://developer.android.com/reference/android/app/PendingIntent)
* [NotificationCompat](https://developer.android.com/reference/androidx/core/app/NotificationCompat)
* [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
* [Receive Messages on Android](https://firebase.google.com/docs/cloud-messaging/android/receive)
* [Firebase Android Setup](https://firebase.google.com/docs/android/setup)
* [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
* [Foreground Services](https://developer.android.com/develop/background-work/services/foreground-services)

# 🗁 Final Notes

Android notifications provide an important communication channel between applications and users.

A well-designed notification system should deliver relevant information, respect user preferences, protect private data, and provide meaningful interactions.

Notification channels, runtime permissions, PendingIntent, and Firebase Cloud Messaging are essential concepts for building modern notification-enabled Android applications.

The next topic is Android Testing, covering unit testing, instrumentation testing, UI testing, Espresso, Compose testing, test doubles, and test automation.
