# iOS Notifications

Notifications allow an iOS application to deliver timely information and actions to users, even when the application is in the background or not running.

iOS supports two primary notification mechanisms:

* **Local notifications:** Generated and scheduled directly by the application on the user's device.
* **Remote notifications (push notifications):** Sent from a remote server through Apple Push Notification service (APNs).

Both mechanisms use the `UserNotifications` framework to manage notification content, authorization, scheduling, delivery, and user interactions.

# 🗁 Notification Architecture

The notification architecture depends on the notification type.

For local notifications, the application schedules a notification through the operating system. For remote notifications, a backend server communicates with APNs, which delivers the notification to the appropriate device.

```mermaid
flowchart TD
    A[iOS Application] --> B{Notification Type}
    B -->|Local| C[UNUserNotificationCenter]
    C --> D[iOS Notification System]
    B -->|Remote| E[Application Backend]
    E --> F[Apple Push Notification Service]
    F --> D
    D --> G[User Notification]
    G --> H[User Interaction]
    H --> I[Application Handles Action]
```

The main components are:

| Component | Responsibility |
|---|---|
| `UserNotifications` | Manages notification authorization, scheduling, and interactions |
| `UNUserNotificationCenter` | Central interface for notification management |
| `UNMutableNotificationContent` | Defines notification content |
| `UNNotificationRequest` | Represents a notification request |
| `UNNotificationTrigger` | Defines when a notification should be delivered |
| APNs | Delivers remote notifications |
| Application backend | Creates and sends push notification requests |
| Device token | Identifies an application installation for APNs delivery |

# 🗁 Local Notifications vs Remote Notifications

| Feature | Local Notifications | Remote Notifications |
|---|---|---|
| Source | Application on the device | Remote backend |
| Delivery | Scheduled locally | Delivered through APNs |
| Internet required | No | Yes, for remote delivery |
| Scheduling | Application-controlled | Backend-controlled or provider-controlled |
| Typical use | Reminders, timers, calendar alerts | Messages, updates, announcements |
| APNs required | No | Yes |

Choose local notifications when the application already knows when an event should occur.

Choose remote notifications when an event originates from a server or another user.

# 🗁 UserNotifications Framework

The `UserNotifications` framework provides APIs for working with local and remote notifications.

Import the framework:

```swift
import UserNotifications
```

The most frequently used types include:

```swift
UNUserNotificationCenter
UNMutableNotificationContent
UNNotificationRequest
UNNotificationTrigger
UNTimeIntervalNotificationTrigger
UNCalendarNotificationTrigger
UNNotificationAction
UNNotificationCategory
UNNotificationResponse
UNNotificationSettings
```

The notification center is the main entry point:

```swift
let notificationCenter = UNUserNotificationCenter.current()
```

It provides methods for:

* Requesting notification authorization.
* Scheduling local notifications.
* Retrieving pending notifications.
* Retrieving delivered notifications.
* Removing scheduled notifications.
* Removing delivered notifications.
* Registering notification categories.
* Assigning a notification delegate.

# 🗁 Notification Authorization

iOS requires user permission before displaying ordinary user-facing notifications.

Request authorization before scheduling notifications or registering for remote notification delivery.

```swift
import UserNotifications

func requestNotificationPermission() {
    let center = UNUserNotificationCenter.current()

    center.requestAuthorization(
        options: [.alert, .badge, .sound]
    ) { granted, error in

        if let error = error {
            print("Authorization error: \(error.localizedDescription)")
            return
        }

        if granted {
            print("Notification permission granted")
        } else {
            print("Notification permission denied")
        }
    }
}
```

Available authorization options include:

| Option | Purpose |
|---|---|
| `.alert` | Allows notification alerts |
| `.badge` | Allows application icon badges |
| `.sound` | Allows notification sounds |
| `.criticalAlert` | Allows eligible critical alerts |
| `.providesAppNotificationSettings` | Indicates that the app provides custom notification settings |
| `.announcement` | Requests support for notification announcements where available |

Critical alerts require a special Apple entitlement and user authorization. They are not available to every application.

# 🗁 Checking Notification Settings

Authorization can change at any time through the iOS Settings application.

Check the current settings rather than assuming that a previous permission request is still valid.

```swift
func checkNotificationSettings() {
    UNUserNotificationCenter.current()
        .getNotificationSettings { settings in

            switch settings.authorizationStatus {
            case .notDetermined:
                print("Permission not requested")

            case .denied:
                print("Permission denied")

            case .authorized:
                print("Permission authorized")

            case .provisional:
                print("Provisional authorization")

            case .ephemeral:
                print("Temporary authorization")

            @unknown default:
                print("Unknown authorization status")
            }
        }
}
```

Authorization statuses:

| Status | Meaning |
|---|---|
| `.notDetermined` | The user has not made a decision |
| `.denied` | The user denied authorization |
| `.authorized` | The application is authorized |
| `.provisional` | Notifications may be delivered quietly |
| `.ephemeral` | Temporary authorization, commonly associated with App Clips |

Authorization does not guarantee that every notification presentation option is enabled. The user can independently configure sounds, banners, badges, and other notification preferences.

# 🗁 Notification Permission Best Practices

* Explain the benefit of notifications before requesting permission.
* Request permission when the user encounters a feature that needs notifications.
* Avoid repeatedly prompting users who have denied permission.
* Provide an in-app settings screen explaining how to enable notifications.
* Check authorization status before relying on notification presentation.
* Do not make essential application functionality depend exclusively on notification permission.

# 🗁 Creating Local Notifications

A local notification consists of three primary elements:

1. Notification content.
2. Notification trigger.
3. Notification request.

```mermaid
flowchart TD
    A[Create Notification Content] --> B[Create Notification Trigger]
    B --> C[Create Notification Request]
    C --> D[Add Request to Notification Center]
    D --> E[Operating System Schedules Notification]
    E --> F[Notification Delivered]
```

# 🗁 Notification Content

Use `UNMutableNotificationContent` to configure the notification.

```swift
import UserNotifications

func createNotificationContent() -> UNMutableNotificationContent {
    let content = UNMutableNotificationContent()

    content.title = "Meeting Reminder"
    content.subtitle = "Project Planning"
    content.body = "Your meeting starts in 10 minutes."
    content.sound = .default
    content.badge = 1

    return content
}
```

Important content properties:

| Property | Description |
|---|---|
| `title` | Main notification heading |
| `subtitle` | Additional notification heading |
| `body` | Notification message |
| `sound` | Sound played when delivered |
| `badge` | Application icon badge number |
| `userInfo` | Custom application data |
| `categoryIdentifier` | Identifies an action category |
| `threadIdentifier` | Groups related notifications |
| `interruptionLevel` | Controls the notification's interruption level |
| `relevanceScore` | Indicates relevance for notification summaries |

# 🗁 Notification Triggers

A trigger determines when a notification should be delivered.

iOS provides several trigger types.

| Trigger | Purpose |
|---|---|
| `UNTimeIntervalNotificationTrigger` | Deliver after a time interval |
| `UNCalendarNotificationTrigger` | Deliver at a calendar date and time |
| `UNLocationNotificationTrigger` | Deliver when entering or leaving a geographic region |

# 🗁 Time Interval Trigger

Use a time interval trigger to schedule a notification after a specified duration.

```swift
func scheduleTimeIntervalNotification() {
    let content = UNMutableNotificationContent()

    content.title = "Reminder"
    content.body = "Your scheduled task is ready."
    content.sound = .default

    let trigger = UNTimeIntervalNotificationTrigger(
        timeInterval: 60,
        repeats: false
    )

    let request = UNNotificationRequest(
        identifier: "task-reminder",
        content: content,
        trigger: trigger
    )

    UNUserNotificationCenter.current().add(request) { error in
        if let error = error {
            print("Scheduling error: \(error.localizedDescription)")
        } else {
            print("Notification scheduled")
        }
    }
}
```

The example schedules a notification approximately one minute after the request is added.

For repeating time interval notifications, the interval must be at least 60 seconds.

# 🗁 Calendar Trigger

Use `UNCalendarNotificationTrigger` to schedule notifications for a specific date and time.

```swift
func scheduleCalendarNotification() {
    let content = UNMutableNotificationContent()

    content.title = "Daily Reminder"
    content.body = "Don't forget to review your tasks."
    content.sound = .default

    var dateComponents = DateComponents()
    dateComponents.hour = 9
    dateComponents.minute = 0

    let trigger = UNCalendarNotificationTrigger(
        dateMatching: dateComponents,
        repeats: true
    )

    let request = UNNotificationRequest(
        identifier: "daily-reminder",
        content: content,
        trigger: trigger
    )

    UNUserNotificationCenter.current().add(request)
}
```

This notification is scheduled for 9:00 AM every day according to the device's calendar and time zone.

For a specific date:

```swift
var dateComponents = DateComponents()

dateComponents.year = 2026
dateComponents.month = 12
dateComponents.day = 25
dateComponents.hour = 8
dateComponents.minute = 30

let trigger = UNCalendarNotificationTrigger(
    dateMatching: dateComponents,
    repeats: false
)
```

Calendar triggers are useful for:

* Birthday reminders.
* Appointment notifications.
* Daily reminders.
* Weekly schedules.
* Event notifications.

# 🗁 Location Trigger

A location trigger can deliver a notification when the device enters or leaves a geographic region.

```swift
import CoreLocation
import UserNotifications

func scheduleLocationNotification() {
    let content = UNMutableNotificationContent()

    content.title = "Location Reminder"
    content.body = "You have arrived at your destination."
    content.sound = .default

    let coordinate = CLLocationCoordinate2D(
        latitude: 23.8103,
        longitude: 90.4125
    )

    let region = CLCircularRegion(
        center: coordinate,
        radius: 100,
        identifier: "office-location"
    )

    region.notifyOnEntry = true
    region.notifyOnExit = false

    let trigger = UNLocationNotificationTrigger(
        region: region,
        repeats: false
    )

    let request = UNNotificationRequest(
        identifier: "office-arrival",
        content: content,
        trigger: trigger
    )

    UNUserNotificationCenter.current().add(request)
}
```

Location notifications require appropriate location authorization and location-related configuration. Background location restrictions and system policies also apply.

# 🗁 Scheduling Notification Requests

Create a `UNNotificationRequest` and add it to the notification center.

```swift
let request = UNNotificationRequest(
    identifier: "order-update",
    content: content,
    trigger: trigger
)

UNUserNotificationCenter.current().add(request) { error in
    if let error = error {
        print(error.localizedDescription)
    }
}
```

The identifier uniquely identifies the notification request within the application's notification center.

Adding a request with an existing identifier replaces the previously pending request with that identifier.

# 🗁 Managing Pending Notifications

Pending notifications are scheduled but have not yet been delivered.

Retrieve them:

```swift
func getPendingNotifications() {
    UNUserNotificationCenter.current()
        .getPendingNotificationRequests { requests in

            for request in requests {
                print("ID: \(request.identifier)")
                print("Title: \(request.content.title)")
                print("Body: \(request.content.body)")
            }
        }
}
```

Remove one pending notification:

```swift
UNUserNotificationCenter.current()
    .removePendingNotificationRequests(
        withIdentifiers: ["task-reminder"]
    )
```

Remove all pending notifications:

```swift
UNUserNotificationCenter.current()
    .removeAllPendingNotificationRequests()
```

# 🗁 Managing Delivered Notifications

Delivered notifications are notifications already presented to the user and still present in the notification center.

Retrieve delivered notifications:

```swift
func getDeliveredNotifications() {
    UNUserNotificationCenter.current()
        .getDeliveredNotifications { notifications in

            for notification in notifications {
                print(notification.request.identifier)
                print(notification.request.content.title)
            }
        }
}
```

Remove a specific delivered notification:

```swift
UNUserNotificationCenter.current()
    .removeDeliveredNotifications(
        withIdentifiers: ["order-update"]
    )
```

Remove all delivered notifications:

```swift
UNUserNotificationCenter.current()
    .removeAllDeliveredNotifications()
```

Removing a delivered notification does not cancel a separate pending request with the same identifier.

# 🗁 Notification Categories and Actions

Notification categories allow applications to add interactive actions to notifications.

For example, a task reminder may provide:

* Complete.
* Snooze.
* Open application.

The application must register notification categories before the corresponding notifications are delivered.

# 🗁 Defining Notification Actions

Create actions using `UNNotificationAction`.

```swift
let completeAction = UNNotificationAction(
    identifier: "COMPLETE_ACTION",
    title: "Complete",
    options: []
)

let snoozeAction = UNNotificationAction(
    identifier: "SNOOZE_ACTION",
    title: "Snooze",
    options: []
)
```

The action identifier is used to determine which action the user selected.

# 🗁 Creating Notification Categories

```swift
let taskCategory = UNNotificationCategory(
    identifier: "TASK_CATEGORY",
    actions: [
        completeAction,
        snoozeAction
    ],
    intentIdentifiers: [],
    options: []
)
```

Register the category:

```swift
func registerNotificationCategories() {
    let center = UNUserNotificationCenter.current()

    center.setNotificationCategories([
        taskCategory
    ])
}
```

# 🗁 Assigning a Category to Notification Content

Set the category identifier on the notification content.

```swift
let content = UNMutableNotificationContent()

content.title = "Task Reminder"
content.body = "Complete your daily report."
content.categoryIdentifier = "TASK_CATEGORY"
content.sound = .default
```

The category identifier must match a registered category.

# 🗁 Handling Notification Actions

Implement `UNUserNotificationCenterDelegate` to receive notification interaction callbacks.

```swift
import UserNotifications

final class NotificationDelegate: NSObject,
    UNUserNotificationCenterDelegate {

    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse,
        withCompletionHandler completionHandler: @escaping () -> Void
    ) {

        switch response.actionIdentifier {

        case "COMPLETE_ACTION":
            print("Task completed")

        case "SNOOZE_ACTION":
            print("Task snoozed")

        case UNNotificationDefaultActionIdentifier:
            print("User opened the notification")

        case UNNotificationDismissActionIdentifier:
            print("User dismissed the notification")

        default:
            break
        }

        completionHandler()
    }
}
```

Register the delegate early in the application lifecycle.

# 🗁 Notification Delegate

The notification delegate handles notification delivery and user interactions while the application is running.

The primary delegate methods are:

| Delegate method | Responsibility |
|---|---|
| `willPresent` | Handles notifications received while the app is in the foreground |
| `didReceive` | Handles notification responses and user actions |

# 🗁 Foreground Notification Presentation

By default, notifications received while an application is in the foreground are not automatically presented as ordinary notification banners.

Implement `willPresent` to choose how the notification should appear.

```swift
extension NotificationDelegate {

    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification,
        withCompletionHandler completionHandler:
            @escaping (UNNotificationPresentationOptions) -> Void
    ) {

        completionHandler([
            .banner,
            .sound,
            .badge
        ])
    }
}
```

Depending on the deployment target, presentation options can include:

* `.banner`
* `.list`
* `.sound`
* `.badge`

# 🗁 Registering the Notification Delegate

For a UIKit application using `AppDelegate`:

```swift
import UIKit
import UserNotifications

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    let notificationDelegate = NotificationDelegate()

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions:
            [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {

        let center = UNUserNotificationCenter.current()

        center.delegate = notificationDelegate

        return true
    }
}
```

Keep a strong reference to the delegate for the application's lifetime.

The delegate should be assigned early, before notifications need to be handled.

# 🗁 Remote Push Notifications

Remote notifications allow a backend server to send information to an iOS application through APNs.

Common use cases include:

* Chat messages.
* Order status updates.
* Payment notifications.
* Security alerts.
* News updates.
* Social activity.
* Account-related announcements.

# 🗁 APNs Architecture

Apple Push Notification service is the delivery infrastructure for remote notifications.

```mermaid
flowchart TD
    A[iOS Application] --> B[Request Notification Authorization]
    B --> C[Register with APNs]
    C --> D[APNs Device Token]
    D --> E[Application Backend]
    F[Application Event] --> E
    E --> G[Create Push Payload]
    G --> H[Send HTTP/2 Request]
    H --> I[Apple Push Notification Service]
    I --> J[Target iOS Device]
    J --> K[Notification Delivery]
```

The typical process is:

1. The application requests notification authorization.
2. The application registers with APNs.
3. APNs returns a device token.
4. The application sends the token to its backend.
5. The backend stores the token for the appropriate application installation.
6. An event occurs on the backend.
7. The backend sends a push request to APNs.
8. APNs attempts to deliver the notification to the device.

APNs handles delivery. It does not replace the application's backend or notification business logic.

# 🗁 Registering for Remote Notifications

Use `UIApplication` to register the application with APNs.

```swift
import UIKit
import UserNotifications

func registerForRemoteNotifications() {
    UNUserNotificationCenter.current()
        .requestAuthorization(
            options: [.alert, .badge, .sound]
        ) { granted, error in

            if let error = error {
                print(error.localizedDescription)
                return
            }

            guard granted else {
                print("Notification permission not granted")
                return
            }

            DispatchQueue.main.async {
                UIApplication.shared.registerForRemoteNotifications()
            }
        }
}
```

Permission and APNs registration are related but separate operations.

The application can register for remote notifications without requesting alert authorization, for example when it only needs background push notifications. User-facing notification permission is still required for ordinary visible alerts.

# 🗁 Receiving the APNs Device Token

Implement the application delegate callback:

```swift
func application(
    _ application: UIApplication,
    didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
) {

    let token = deviceToken.map {
        String(format: "%02.2hhx", $0)
    }.joined()

    print("APNs Device Token: \(token)")

    sendDeviceTokenToBackend(token)
}
```

Handle registration failure:

```swift
func application(
    _ application: UIApplication,
    didFailToRegisterForRemoteNotificationsWithError error: Error
) {

    print("APNs registration failed: \(error.localizedDescription)")
}
```

# 🗁 Sending the Device Token to a Backend

The backend needs the APNs device token to send remote notifications to the application installation.

A simplified example:

```swift
func sendDeviceTokenToBackend(_ token: String) {
    guard let url = URL(
        string: "https://api.example.com/devices/register"
    ) else {
        return
    }

    var request = URLRequest(url: url)

    request.httpMethod = "POST"

    request.setValue(
        "application/json",
        forHTTPHeaderField: "Content-Type"
    )

    let body: [String: String] = [
        "deviceToken": token,
        "platform": "ios"
    ]

    request.httpBody = try? JSONSerialization.data(
        withJSONObject: body
    )

    URLSession.shared.dataTask(with: request) { data, response, error in

        if let error = error {
            print("Token registration error: \(error)")
            return
        }

        print("Device token submitted")
    }.resume()
}
```

This is a simplified integration example. A production implementation should also authenticate the request, handle HTTP response codes, associate the installation with the correct account, and manage token updates.

# 🗁 Device Token Management

Device tokens identify an application installation for APNs delivery.

Important considerations:

* Treat device tokens as installation-specific identifiers.
* Send updated tokens to the backend when received.
* Do not assume tokens remain unchanged indefinitely.
* Remove invalid or obsolete tokens when APNs reports that they are no longer valid.
* Associate tokens with the correct application and APNs environment.
* Handle account logout and account switching appropriately.
* Avoid exposing tokens in public logs or analytics.

A device token is not a substitute for application authentication.

# 🗁 APNs Provider Authentication

The backend authenticates with APNs using a provider authentication token or an appropriate certificate-based method.

Token-based authentication commonly uses:

* An Apple Developer Team ID.
* An APNs authentication key.
* A Key ID.
* A signed JSON Web Token (JWT).

The backend generates and signs the provider token using its protected APNs authentication key.

The private authentication key must remain on the backend. Never embed it in an iOS application.

APNs HTTP/2 endpoints:

| Environment | Endpoint |
|---|---|
| Development / Sandbox | `https://api.sandbox.push.apple.com` |
| Production | `https://api.push.apple.com` |

The backend sends an HTTP/2 request to the appropriate endpoint using the device token in the request path.

# 🗁 APNs Push Payload

A push notification contains a JSON payload.

Example alert payload:

```json
{
  "aps": {
    "alert": {
      "title": "Order Update",
      "subtitle": "Delivery Status",
      "body": "Your order is on its way."
    },
    "sound": "default",
    "badge": 1
  },
  "order_id": "ORD-10025",
  "event_type": "order_update"
}
```

The `aps` dictionary contains Apple-defined notification properties.

Custom application data can be placed alongside `aps`.

| Payload key | Purpose |
|---|---|
| `aps` | Apple notification payload |
| `alert` | Visible notification content |
| `sound` | Notification sound |
| `badge` | Application icon badge |
| `category` | Notification action category |
| `thread-id` | Notification grouping identifier |
| `content-available` | Indicates background content availability |
| `mutable-content` | Enables notification service extension processing |
| `interruption-level` | Notification interruption level |
| `relevance-score` | Relevance for notification summaries |

The APNs payload has a size limit of 4 KB for standard remote notifications. Keep payloads compact and retrieve larger application data from the backend when necessary.

# 🗁 Alert Notifications

Alert notifications display visible content to the user.

Example:

```json
{
  "aps": {
    "alert": {
      "title": "New Message",
      "body": "You have received a new message."
    },
    "sound": "default",
    "badge": 1
  }
}
```

Alert notifications are appropriate for events requiring user attention.

# 🗁 Silent Push Notifications

A silent push notification informs the application that new data may be available.

Example:

```json
{
  "aps": {
    "content-available": 1
  },
  "event_type": "refresh_data"
}
```

The backend should send the appropriate APNs headers for a background push, including:

```text
apns-push-type: background
apns-priority: 5
```

Silent notifications:

* Do not display an ordinary alert.
* Do not play a notification sound.
* Do not automatically display a badge.
* May allow the system to wake the application briefly.
* Are subject to system scheduling, throttling, and background execution limits.

They are not guaranteed delivery or execution mechanisms. iOS may delay or suppress background notifications based on device conditions and application behavior.

# 🗁 Handling Remote Notifications

For a UIKit application, implement the remote notification callback when background processing is required.

```swift
func application(
    _ application: UIApplication,
    didReceiveRemoteNotification userInfo: [AnyHashable: Any],
    fetchCompletionHandler completionHandler:
        @escaping (UIBackgroundFetchResult) -> Void
) {

    guard let eventType = userInfo["event_type"] as? String else {
        completionHandler(.noData)
        return
    }

    if eventType == "refresh_data" {
        // Fetch updated data from the backend.
        completionHandler(.newData)
    } else {
        completionHandler(.noData)
    }
}
```

For background remote notifications, enable the appropriate Background Modes capability and configure Remote notifications.

This callback does not replace notification delegate methods used for foreground presentation and notification response handling.

# 🗁 Notification Service Extension

A Notification Service Extension allows an application to modify an incoming remote notification before iOS displays it.

Typical use cases:

* Decrypting notification content.
* Downloading images.
* Updating notification text.
* Processing encrypted message previews.
* Adding rich notification attachments.

The APNs payload must contain:

```json
{
  "aps": {
    "alert": {
      "title": "New Message",
      "body": "You received a new message."
    },
    "mutable-content": 1
  },
  "image_url": "https://example.com/images/message.jpg"
}
```

The `mutable-content` value must be `1` for the notification service extension to process an eligible alert notification.

# 🗁 Implementing UNNotificationServiceExtension

Create a Notification Service Extension target in Xcode.

Then implement the extension class:

```swift
import UserNotifications

class NotificationService: UNNotificationServiceExtension {

    private var contentHandler:
        ((UNNotificationContent) -> Void)?

    private var bestAttemptContent:
        UNMutableNotificationContent?

    override func didReceive(
        _ request: UNNotificationRequest,
        withContentHandler contentHandler:
            @escaping (UNNotificationContent) -> Void
    ) {

        self.contentHandler = contentHandler

        bestAttemptContent =
            request.content.mutableCopy() as? UNMutableNotificationContent

        guard let content = bestAttemptContent else {
            contentHandler(request.content)
            return
        }

        content.title = "Updated: \(content.title)"
        contentHandler(content)
    }

    override func serviceExtensionTimeWillExpire() {
        if let content = bestAttemptContent {
            contentHandler?(content)
        }
    }
}
```

The extension has a limited execution time. It must call its content handler promptly, including when its processing cannot finish before the system's deadline.

# 🗁 Rich Notifications and Attachments

Rich notifications can display images, audio, and video attachments.

For local notifications, use `UNNotificationAttachment`.

```swift
func scheduleRichNotification(imageURL: URL) {
    let content = UNMutableNotificationContent()

    content.title = "New Photo"
    content.body = "A new photo is available."

    do {
        let attachment = try UNNotificationAttachment(
            identifier: "photo",
            url: imageURL
        )

        content.attachments = [attachment]

    } catch {
        print("Attachment error: \(error.localizedDescription)")
    }

    let trigger = UNTimeIntervalNotificationTrigger(
        timeInterval: 5,
        repeats: false
    )

    let request = UNNotificationRequest(
        identifier: "rich-notification",
        content: content,
        trigger: trigger
    )

    UNUserNotificationCenter.current().add(request)
}
```

The attachment must use a supported media format and an accessible local file URL. For remote media, download the file first.

# 🗁 Downloading Media in a Notification Service Extension

A simplified image download example:

```swift
import UserNotifications

class NotificationService: UNNotificationServiceExtension {

    private var contentHandler:
        ((UNNotificationContent) -> Void)?

    private var bestAttemptContent:
        UNMutableNotificationContent?

    override func didReceive(
        _ request: UNNotificationRequest,
        withContentHandler contentHandler:
            @escaping (UNNotificationContent) -> Void
    ) {

        self.contentHandler = contentHandler

        guard let content = request.content.mutableCopy()
            as? UNMutableNotificationContent else {

            contentHandler(request.content)
            return
        }

        bestAttemptContent = content

        guard
            let urlString = request.content.userInfo["image_url"] as? String,
            let url = URL(string: urlString)
        else {
            contentHandler(content)
            return
        }

        URLSession.shared.downloadTask(with: url) {
            temporaryURL, response, error in

            defer {
                if let content = self.bestAttemptContent {
                    contentHandler(content)
                }
            }

            guard
                error == nil,
                let temporaryURL = temporaryURL
            else {
                return
            }

            let fileExtension = url.pathExtension.isEmpty
                ? "jpg"
                : url.pathExtension

            let destinationURL = FileManager.default.temporaryDirectory
                .appendingPathComponent(UUID().uuidString)
                .appendingPathExtension(fileExtension)

            do {
                try FileManager.default.moveItem(
                    at: temporaryURL,
                    to: destinationURL
                )

                let attachment = try UNNotificationAttachment(
                    identifier: "notification-image",
                    url: destinationURL
                )

                self.bestAttemptContent?.attachments = [attachment]

            } catch {
                print("Attachment processing failed: \(error)")
            }
        }.resume()
    }

    override func serviceExtensionTimeWillExpire() {
        if let content = bestAttemptContent {
            contentHandler?(content)
        }
    }
}
```

For production code, ensure the completion handler is called exactly once. Use explicit completion-state management to prevent competing completion paths, validate the downloaded response and media type, enforce download size limits, and handle temporary file cleanup.

# 🗁 Notification Content Extension

A Notification Content Extension provides a custom interface for displaying notification content.

Unlike a Notification Service Extension, which modifies notification content before presentation, a Content Extension changes how an eligible notification is visually presented.

Typical use cases:

* Custom message previews.
* Rich media layouts.
* Interactive notification interfaces.
* Specialized notification presentation.

Create a Notification Content Extension target in Xcode.

The extension generally includes:

* `NotificationViewController.swift`
* A storyboard or supported interface configuration.
* An extension `Info.plist`.

Implement `UNNotificationContentExtension`:

```swift
import UIKit
import UserNotifications
import UserNotificationsUI

class NotificationViewController: UIViewController,
    UNNotificationContentExtension {

    @IBOutlet weak var titleLabel: UILabel!
    @IBOutlet weak var messageLabel: UILabel!

    func didReceive(
        _ notification: UNNotification
    ) {

        let content = notification.request.content

        titleLabel.text = content.title
        messageLabel.text = content.body
    }
}
```

A content extension must declare the appropriate notification category in its extension configuration.

The system controls the extension's presentation area and lifecycle. It is not a replacement for a full application screen.

# 🗁 Notification Grouping

The `threadIdentifier` property groups related notifications.

```swift
let content = UNMutableNotificationContent()

content.title = "New Message"
content.body = "You received a message from Alex."
content.threadIdentifier = "conversation-123"
```

For remote notifications, use the `thread-id` property inside `aps`:

```json
{
  "aps": {
    "alert": {
      "title": "New Message",
      "body": "You received a message."
    },
    "thread-id": "conversation-123"
  }
}
```

Grouping is useful for:

* Chat conversations.
* Order updates.
* Project activity.
* Email threads.
* Repeated application events.

# 🗁 Interruption Levels

iOS provides interruption levels to indicate how a notification should affect the user.

The `interruptionLevel` property is available on `UNMutableNotificationContent`.

| Level | Description |
|---|---|
| `.passive` | Does not actively interrupt the user |
| `.active` | Default interruption behavior |
| `.timeSensitive` | May break through some notification controls when permitted |
| `.critical` | Uses critical alert behavior and requires a special entitlement |

Example:

```swift
let content = UNMutableNotificationContent()

content.title = "Delivery Update"
content.body = "Your package is arriving soon."
content.interruptionLevel = .timeSensitive
```

Time-sensitive notifications should be used only when the information genuinely requires timely attention.

A notification's interruption level does not override every user setting or guarantee immediate delivery.

# 🗁 Relevance Score and Notification Summaries

The relevance score indicates how important a notification is when the system organizes notification summaries.

```swift
let content = UNMutableNotificationContent()

content.title = "Important Update"
content.body = "Your scheduled meeting has changed."
content.relevanceScore = 0.9
```

The score is a value between `0.0` and `1.0`.

A higher score indicates greater relevance. It does not guarantee a particular presentation position or delivery time.

Notification summaries and Focus behavior remain controlled by iOS and the user's settings.

# 🗁 Badge Management

A badge is the numeric indicator displayed on an application icon.

Set a badge through notification content:

```swift
content.badge = 3
```

Set a badge directly through the notification center:

```swift
UNUserNotificationCenter.current()
    .setBadgeCount(5) { error in

        if let error = error {
            print("Badge update failed: \(error)")
        }
    }
```

Clear the badge:

```swift
UNUserNotificationCenter.current()
    .setBadgeCount(0)
```

Badge management should reflect the application's actual unread or pending state.

Avoid incrementing badge counts blindly because notifications may be delivered more than once or arrive in an unexpected order.

# 🗁 SwiftUI Notification Integration

SwiftUI applications can configure notification handling through an application delegate adaptor.

Create an application delegate:

```swift
import UIKit
import UserNotifications

class AppDelegate: NSObject,
    UIApplicationDelegate,
    UNUserNotificationCenterDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions:
            [UIApplication.LaunchOptionsKey: Any]? = nil
    ) -> Bool {

        UNUserNotificationCenter.current().delegate = self

        return true
    }

    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification,
        withCompletionHandler completionHandler:
            @escaping (UNNotificationPresentationOptions) -> Void
    ) {

        completionHandler([.banner, .sound, .badge])
    }

    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse,
        withCompletionHandler completionHandler: @escaping () -> Void
    ) {

        print("Notification selected")

        completionHandler()
    }
}
```

Connect it to the SwiftUI application:

```swift
import SwiftUI

@main
struct NotificationDemoApp: App {

    @UIApplicationDelegateAdaptor(AppDelegate.self)
    var appDelegate

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

The application can request notification authorization from a SwiftUI view or an application service.

# 🗁 Notification Manager in SwiftUI

A dedicated notification manager keeps notification operations separate from the user interface.

```swift
import UserNotifications

final class NotificationManager {

    static let shared = NotificationManager()

    private let center = UNUserNotificationCenter.current()

    private init() {}

    func requestPermission(
        completion: @escaping (Bool) -> Void
    ) {

        center.requestAuthorization(
            options: [.alert, .badge, .sound]
        ) { granted, error in

            if let error = error {
                print(error.localizedDescription)
                completion(false)
                return
            }

            completion(granted)
        }
    }

    func scheduleReminder(
        title: String,
        body: String,
        after seconds: TimeInterval
    ) {

        let content = UNMutableNotificationContent()

        content.title = title
        content.body = body
        content.sound = .default

        let trigger = UNTimeIntervalNotificationTrigger(
            timeInterval: seconds,
            repeats: false
        )

        let request = UNNotificationRequest(
            identifier: UUID().uuidString,
            content: content,
            trigger: trigger
        )

        center.add(request) { error in
            if let error = error {
                print(error.localizedDescription)
            }
        }
    }

    func cancelReminder(identifier: String) {
        center.removePendingNotificationRequests(
            withIdentifiers: [identifier]
        )
    }
}
```

Example usage:

```swift
NotificationManager.shared.requestPermission { granted in

    guard granted else {
        return
    }

    NotificationManager.shared.scheduleReminder(
        title: "Study Reminder",
        body: "Continue your learning session.",
        after: 30
    )
}
```

For a larger application, consider using async/await wrappers, dependency injection, and a dedicated notification service.

# 🗁 Deep Linking from Notifications

Notifications often direct users to a specific screen.

For example:

* A message notification opens a conversation.
* An order notification opens order details.
* A payment notification opens a transaction.
* A task notification opens a task detail screen.

Include a routing identifier in the notification payload.

```json
{
  "aps": {
    "alert": {
      "title": "New Message",
      "body": "You received a message."
    }
  },
  "route": "conversation",
  "conversation_id": "12345"
}
```

Read the custom data when the user interacts with the notification.

```swift
func userNotificationCenter(
    _ center: UNUserNotificationCenter,
    didReceive response: UNNotificationResponse,
    withCompletionHandler completionHandler: @escaping () -> Void
) {

    let userInfo = response.notification.request.content.userInfo

    if let route = userInfo["route"] as? String,
       let conversationID = userInfo["conversation_id"] as? String {

        print("Open route: \(route)")
        print("Conversation ID: \(conversationID)")

        // Send the destination to the application's navigation system.
    }

    completionHandler()
}
```

In SwiftUI, a shared navigation coordinator can receive the destination and update the navigation path.

```swift
import SwiftUI

final class NavigationCoordinator: ObservableObject {

    @Published var selectedConversationID: String?

    func openConversation(id: String) {
        selectedConversationID = id
    }
}
```

Validate routing data before opening a destination. The application should verify that the current user is authorized to access the requested resource.

# 🗁 Notification Security and Privacy

Notification payloads can be visible on a lock screen, depending on the user's settings.

Follow these practices:

* Do not include passwords, access tokens, API secrets, or private credentials in notification payloads.
* Avoid sending sensitive personal information in visible notification text.
* Use opaque identifiers instead of exposing confidential database records.
* Fetch protected data from authenticated backend APIs after the user opens the application.
* Validate all custom payload fields before using them.
* Verify user permissions before displaying protected application data.
* Keep APNs authentication keys on the backend.
* Use HTTPS for application-to-backend communication.
* Avoid logging sensitive notification payloads.
* Remove obsolete device tokens from backend records.
* Handle account logout and device reassignment correctly.

For applications handling confidential information, provide generic notification previews and let the user view sensitive details after authentication.

# 🗁 Notification Testing

Notification behavior should be tested on both simulators and physical devices.

Testing areas include:

| Test | Expected behavior |
|---|---|
| Authorization granted | Application can request notification delivery |
| Authorization denied | Application handles restricted notification access |
| Local notification | Scheduled notification is delivered |
| Repeating notification | Notification repeats according to its trigger |
| Notification cancellation | Pending request is removed |
| Foreground notification | Delegate controls presentation |
| Background notification | System handles delivery according to its policies |
| Notification action | Correct action callback is executed |
| Push notification | APNs delivers an eligible remote notification |
| Silent push | Background processing may occur when permitted |
| Rich notification | Attachment is displayed when supported |
| Deep linking | Correct application destination opens |

# 🗁 Simulator vs Physical Device

Some notification features behave differently between simulators and physical devices.

| Feature | Simulator | Physical Device |
|---|---|---|
| Local notifications | Supported | Supported |
| Authorization testing | Supported | Supported |
| APNs push testing | Supported in supported simulator environments and configurations | Supported |
| Device token registration | Supported in supported environments | Supported |
| Location notifications | Depends on simulated location | Uses device location |
| Background execution | Subject to simulator limitations | Subject to real device policies |

Physical-device testing remains important for validating real-world APNs registration, background behavior, Focus settings, notification presentation, and device-specific conditions.

# 🗁 Testing Remote Notifications

A remote push notification can be sent through an APNs provider or a suitable testing tool.

For a development build:

1. Enable the Push Notifications capability in Xcode.
2. Configure the correct Apple Developer App ID.
3. Register the device with APNs.
4. Retrieve the device token.
5. Configure the backend with APNs provider authentication.
6. Send a test notification to the sandbox APNs endpoint.
7. Verify the notification on the target device.

For production builds, use the production APNs environment.

The APNs environment must match the token's environment. A token from one environment cannot be used interchangeably with the other.

# 🗁 Common Notification Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Notification does not appear | Authorization denied | Check notification settings |
| No device token | APNs registration failed | Check capabilities, provisioning, and network access |
| Push request rejected | Invalid provider authentication | Verify APNs key, JWT, and Team ID |
| Invalid device token | Wrong environment or obsolete token | Verify token and APNs endpoint |
| Foreground notification invisible | Presentation options not configured | Implement `willPresent` |
| Notification action missing | Category not registered | Register the category before delivery |
| Rich image missing | Unsupported format or failed download | Validate media and extension processing |
| Silent push not processed | Background execution restrictions | Check payload, headers, and Background Modes |
| Notification opens wrong screen | Invalid routing data | Validate identifiers and navigation handling |
| Badge is incorrect | Inconsistent badge updates | Synchronize badge state with backend data |
| Notification arrives late | System scheduling or delivery conditions | Review interruption level and delivery expectations |

# 🗁 Notification Best Practices

**Architecture**

* Keep notification logic in a dedicated service.
* Separate local notification scheduling from remote push infrastructure.
* Use stable notification identifiers where cancellation or replacement is required.
* Keep APNs authentication and backend delivery logic server-side.

**User Experience**

* Request permission at an appropriate point in the user journey.
* Use meaningful titles and concise notification messages.
* Provide useful notification actions.
* Group related notifications with thread identifiers.
* Avoid unnecessary or repetitive notifications.
* Respect Focus, notification summaries, and user preferences.

**Reliability**

* Handle APNs registration failures.
* Update device tokens on the backend.
* Handle duplicate and delayed notifications.
* Do not assume silent notifications are guaranteed.
* Use backend synchronization as the source of truth for important application data.
* Ensure notification processing completes within extension and background execution limits.

**Security**

* Never expose credentials in notification payloads.
* Validate all notification data.
* Keep provider authentication keys outside the application.
* Use authenticated APIs to retrieve sensitive content.
* Verify access permissions before navigating to protected resources.

# 🗁 iOS Notification Implementation Checklist

* [ ] Import the `UserNotifications` framework.
* [ ] Configure the application notification delegate.
* [ ] Request notification authorization when appropriate.
* [ ] Check current authorization settings.
* [ ] Register notification categories and actions.
* [ ] Implement local notification scheduling where required.
* [ ] Implement pending and delivered notification management.
* [ ] Enable the Push Notifications capability for remote notifications.
* [ ] Register the application with APNs.
* [ ] Send device tokens securely to the backend.
* [ ] Configure APNs provider authentication on the backend.
* [ ] Handle foreground notification presentation.
* [ ] Handle notification responses and custom actions.
* [ ] Implement background processing only when necessary.
* [ ] Configure notification extensions for rich notifications when required.
* [ ] Implement notification deep linking.
* [ ] Validate notification payloads and protect sensitive data.
* [ ] Test authorization, delivery, actions, and navigation.
* [ ] Verify development and production APNs environments.

# 🗁 Official Documentation

* [UserNotifications Framework](https://developer.apple.com/documentation/usernotifications)
* [UNUserNotificationCenter](https://developer.apple.com/documentation/usernotifications/unusernotificationcenter)
* [UNNotificationRequest](https://developer.apple.com/documentation/usernotifications/unnotificationrequest)
* [UNNotificationTrigger](https://developer.apple.com/documentation/usernotifications/unnotificationtrigger)
* [UNNotificationServiceExtension](https://developer.apple.com/documentation/usernotifications/unnotificationserviceextension)
* [UNNotificationContentExtension](https://developer.apple.com/documentation/usernotificationsui/unnotificationcontentextension)
* [Apple Push Notification Service](https://developer.apple.com/documentation/usernotifications/setting-up-a-remote-notification-server)
* [APNs Provider API](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns)
* [UIApplication Remote Notification Registration](https://developer.apple.com/documentation/uikit/uiapplication/registerforremotenotifications())
