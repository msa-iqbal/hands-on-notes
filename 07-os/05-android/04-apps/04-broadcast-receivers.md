# Android Broadcast Receivers

A Broadcast Receiver is an Android application component that allows an application to receive and respond to broadcast messages from the Android system or other applications.

Broadcasts communicate that an event has occurred.

Examples include:

* Device boot completion.
* Battery level changes.
* Network connectivity changes.
* Time zone changes.
* Custom application events.
* Certain device and system state changes.

A Broadcast Receiver does not provide a user interface. It receives a broadcast through its `onReceive()` callback and performs a short operation in response.

# 🗁 Understanding Broadcast Receivers

Android uses broadcasts to communicate events between system components and applications.

A Broadcast Receiver listens for matching broadcast Intents and receives them when the corresponding events are delivered.

### 🖆 Broadcast architecture

```mermaid
flowchart TD
    A[Event Occurs] --> B[Broadcast Intent Created]
    B --> C[Android Broadcast System]
    C --> D[Matching Receiver]
    D --> E[onReceive]
    E --> F[Handle Event]
```

### 🖆 Broadcast Receiver responsibilities

* Receive broadcast Intents.
* Respond to system events.
* Handle application-specific broadcast messages.
* Trigger short operations.
* Coordinate event-driven application behavior.

# 🗁 Broadcast Receiver Components

A Broadcast Receiver is implemented by extending the `BroadcastReceiver` class.

The main callback is:

```kotlin
override fun onReceive(
    context: Context,
    intent: Intent
)
```

### 🖆 Basic structure

```kotlin
class MyReceiver : BroadcastReceiver() {

    override fun onReceive(
        context: Context,
        intent: Intent
    ) {

        Log.d(
            "MyReceiver",
            "Broadcast received: ${intent.action}"
        )
    }
}
```

### 🖆 Important elements

| Element | Description |
|---|---|
| `BroadcastReceiver` | Base class for broadcast receivers |
| `onReceive()` | Callback invoked when a matching broadcast is delivered |
| `Context` | Provides access to application and framework functionality |
| `Intent` | Contains the broadcast action and associated data |
| `intent.action` | Identifies the event or operation |

# 🗁 Types of Broadcast Receivers

Android supports two common receiver registration approaches.

### 🖆 Manifest-declared Receiver

A receiver is declared in `AndroidManifest.xml`.

Android can discover and deliver eligible broadcasts to the receiver according to platform restrictions and application state.

```xml
<receiver
    android:name=".BootReceiver"
    android:enabled="true"
    android:exported="false" />
```

### 🖆 Context-registered Receiver

A receiver is registered dynamically through a Context.

It generally receives broadcasts while the registration remains active.

```kotlin
private val receiver = MyReceiver()

val filter = IntentFilter(
    Intent.ACTION_BATTERY_CHANGED
)

registerReceiver(
    receiver,
    filter
)
```

Unregister it when it is no longer needed:

```kotlin
unregisterReceiver(receiver)
```

### 🖆 Registration comparison

| Feature | Manifest-declared | Context-registered |
|---|---|---|
| Registration | Manifest | Runtime code |
| Lifetime | Defined by application configuration and system rules | Usually tied to registration lifetime |
| Dynamic filtering | Limited to manifest configuration | Can be configured at runtime |
| Suitable for | Eligible system or application broadcasts | Events needed while a component or application is active |
| Cleanup | No explicit unregister call | Must unregister when appropriate |

# 🗁 Creating a Manifest-Declared Receiver

Manifest-declared receivers are useful when an application needs to receive broadcasts that support manifest registration.

### 🖆 Receiver implementation

```kotlin
class BootReceiver : BroadcastReceiver() {

    override fun onReceive(
        context: Context,
        intent: Intent
    ) {

        if (intent.action == Intent.ACTION_BOOT_COMPLETED) {

            Log.d(
                "BootReceiver",
                "Device boot completed"
            )
        }
    }
}
```

### 🖆 AndroidManifest.xml

```xml
<manifest>

    <uses-permission
        android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

    <application>

        <receiver
            android:name=".BootReceiver"
            android:enabled="true"
            android:exported="false">

            <intent-filter>
                <action
                    android:name="android.intent.action.BOOT_COMPLETED" />
            </intent-filter>

        </receiver>

    </application>

</manifest>
```

The `RECEIVE_BOOT_COMPLETED` permission allows the application to receive the boot-completed broadcast.

Boot receivers are subject to platform and application-state restrictions. They should perform only appropriate initialization and schedule additional work when necessary.

# 🗁 Creating a Context-Registered Receiver

Context-registered receivers are useful when an application needs to listen for events only during a particular period.

### 🖆 Receiver implementation

```kotlin
class NetworkReceiver : BroadcastReceiver() {

    override fun onReceive(
        context: Context,
        intent: Intent
    ) {

        when (intent.action) {

            ConnectivityManager.CONNECTIVITY_ACTION -> {
                Log.d(
                    "NetworkReceiver",
                    "Connectivity event received"
                )
            }
        }
    }
}
```

`CONNECTIVITY_ACTION` is deprecated for many application use cases and has restrictions on newer Android versions. Use the appropriate connectivity APIs, such as `ConnectivityManager.NetworkCallback`, for modern network-state monitoring.

### 🖆 Registering the Receiver

```kotlin
private val networkReceiver = NetworkReceiver()

override fun onStart() {
    super.onStart()

    val filter = IntentFilter(
        ConnectivityManager.CONNECTIVITY_ACTION
    )

    ContextCompat.registerReceiver(
        this,
        networkReceiver,
        filter,
        ContextCompat.RECEIVER_NOT_EXPORTED
    )
}
```

### 🖆 Unregistering the Receiver

```kotlin
override fun onStop() {
    super.onStop()

    unregisterReceiver(networkReceiver)
}
```

The example demonstrates lifecycle-based registration. For actual network monitoring, prefer `ConnectivityManager.NetworkCallback`.

# 🗁 Broadcast Intents

Broadcasts are delivered using Intent objects.

An Intent identifies the broadcast action and can carry additional data.

### 🖆 Common Intent actions

| Action | Description |
|---|---|
| `ACTION_BOOT_COMPLETED` | Device boot completed |
| `ACTION_BATTERY_CHANGED` | Battery state changed |
| `ACTION_POWER_CONNECTED` | External power connected |
| `ACTION_POWER_DISCONNECTED` | External power disconnected |
| `ACTION_TIMEZONE_CHANGED` | Device time zone changed |
| `ACTION_AIRPLANE_MODE_CHANGED` | Airplane mode state changed |
| `ACTION_SCREEN_ON` | Screen turned on |
| `ACTION_SCREEN_OFF` | Screen turned off |

Not every system broadcast is available through every registration mechanism. Some broadcasts are protected, restricted, or subject to special delivery rules.

# 🗁 Sending Custom Broadcasts

Applications can send their own broadcast Intents to communicate application-specific events.

### 🖆 Sending a broadcast

```kotlin
val intent = Intent("com.example.app.ACTION_DATA_UPDATED")

intent.setPackage(packageName)

intent.putExtra("RECORD_ID", 101)

sendBroadcast(intent)
```

Using `setPackage()` restricts delivery to the specified application package.

### 🖆 Receiving the custom broadcast

```kotlin
class DataReceiver : BroadcastReceiver() {

    override fun onReceive(
        context: Context,
        intent: Intent
    ) {

        if (intent.action == "com.example.app.ACTION_DATA_UPDATED") {

            val recordId = intent.getIntExtra(
                "RECORD_ID",
                -1
            )

            Log.d(
                "DataReceiver",
                "Updated record: $recordId"
            )
        }
    }
}
```

### 🖆 Registering the custom receiver

```kotlin
private val dataReceiver = DataReceiver()

override fun onStart() {
    super.onStart()

    val filter = IntentFilter(
        "com.example.app.ACTION_DATA_UPDATED"
    )

    ContextCompat.registerReceiver(
        this,
        dataReceiver,
        filter,
        ContextCompat.RECEIVER_NOT_EXPORTED
    )
}

override fun onStop() {
    super.onStop()

    unregisterReceiver(dataReceiver)
}
```

# 🗁 Broadcast Delivery Types

Android provides different broadcast delivery mechanisms.

### 🖆 Normal Broadcast

A normal broadcast is sent using `sendBroadcast()`.

Receivers matching the broadcast can receive it according to Android's delivery and security rules.

```kotlin
sendBroadcast(
    Intent("com.example.app.ACTION_REFRESH")
        .setPackage(packageName)
)
```

### 🖆 Ordered Broadcast

An ordered broadcast is delivered to receivers according to priority and system-defined ordering rules.

```kotlin
sendOrderedBroadcast(
    Intent("com.example.app.ACTION_PROCESS"),
    null
)
```

Ordered broadcasts allow receivers to participate in a sequential delivery process.

They are subject to platform restrictions, and applications should not rely on them as a general-purpose inter-application messaging mechanism.

### 🖆 Broadcast comparison

| Type | Behavior |
|---|---|
| Normal | Delivered without application-controlled sequential ordering |
| Ordered | Delivered through an ordered sequence of receivers |
| Sticky | Retains the latest broadcast for later retrieval; generally deprecated and discouraged for application design |

# 🗁 Broadcast Receiver Lifecycle

A Broadcast Receiver has a short execution lifecycle.

When Android delivers a broadcast, it creates or activates the receiver as appropriate and invokes `onReceive()`.

After `onReceive()` returns, the receiver is no longer considered active.

### 🖆 Receiver lifecycle flow

```mermaid
flowchart TD
    A[Broadcast Delivered] --> B[Receiver Activated]
    B --> C[onReceive]
    C --> D[Handle Event]
    D --> E[onReceive Returns]
    E --> F[Receiver Execution Ends]
```

### 🖆 Important lifecycle considerations

* `onReceive()` normally executes on the application's main thread.
* It should perform short operations.
* Long-running work should be delegated.
* A receiver should not assume its process remains alive after the callback.
* Asynchronous work should use an appropriate background-work mechanism.

# 🗁 goAsync()

`goAsync()` allows a receiver to continue limited asynchronous processing after `onReceive()` returns.

It returns a `PendingResult` that must eventually be completed using `finish()`.

### 🖆 Example

```kotlin
class DataReceiver : BroadcastReceiver() {

    override fun onReceive(
        context: Context,
        intent: Intent
    ) {

        val pendingResult = goAsync()

        val executor = Executors.newSingleThreadExecutor()

        executor.execute {

            try {
                // Perform short asynchronous processing.

                Log.d(
                    "DataReceiver",
                    "Background processing completed"
                )

            } finally {
                pendingResult.finish()
                executor.shutdown()
            }
        }
    }
}
```

`goAsync()` does not provide unlimited background execution time. It is intended for short work that needs to continue beyond the callback's immediate execution.

For longer or persistent operations, schedule work through WorkManager or another suitable API.

# 🗁 Broadcast Receiver and Security

Broadcasts can cross application boundaries, so receiver configuration and Intent validation are important.

### 🖆 Security considerations

* Use `android:exported="false"` for internal manifest receivers.
* Use explicit or package-restricted broadcasts when possible.
* Protect externally accessible receivers with appropriate permissions.
* Validate all incoming Intent actions and extras.
* Avoid trusting data from external applications.
* Use appropriate receiver export flags for runtime registration.
* Do not expose sensitive operations through unrestricted broadcasts.

### 🖆 Runtime receiver export flags

For applications targeting Android 13 or later, context-registered receivers generally must specify whether they are exported or not exported, unless an applicable system-only exception exists.

AndroidX provides convenient constants:

```kotlin
ContextCompat.RECEIVER_EXPORTED
```

```kotlin
ContextCompat.RECEIVER_NOT_EXPORTED
```

Use `RECEIVER_NOT_EXPORTED` for application-internal broadcasts.

Use `RECEIVER_EXPORTED` only when external applications or applicable system broadcasts need to reach the receiver, with appropriate security controls.

Some system broadcasts originate from highly privileged system components and may require special handling. Verify the requirements for the specific broadcast being received.

# 🗁 Broadcast Restrictions in Modern Android

Android has introduced broadcast restrictions to improve performance, protect battery life, and reduce unnecessary background execution.

### 🖆 Important restrictions

* Many implicit broadcasts cannot be received through manifest-declared receivers by applications targeting newer Android versions.
* Some broadcasts are restricted to runtime-registered receivers.
* Certain system broadcasts are protected.
* Background execution policies affect what receivers can do after delivery.
* Receiver execution time is limited.
* Applications should avoid using broadcasts as a substitute for persistent background work.

### 🖆 Recommended alternatives

| Requirement | Recommended API |
|---|---|
| Network connectivity monitoring | `ConnectivityManager.NetworkCallback` |
| Persistent background work | WorkManager |
| Application component communication | Explicit Intents or suitable architecture components |
| Scheduled operations | WorkManager or appropriate scheduling APIs |
| UI state updates | ViewModel and observable state |
| Ongoing user-visible operation | Foreground Service when eligible |

# 🗁 Broadcast Receiver vs Service

Broadcast Receivers and Services serve different purposes.

| Feature | Broadcast Receiver | Service |
|---|---|---|
| Main purpose | Respond to events | Perform component-based operations |
| User interface | No | No |
| Execution model | Short callback | Component lifecycle |
| Main callback | `onReceive()` | Service lifecycle callbacks |
| Typical duration | Short | Depends on service type and platform restrictions |
| Background execution | Limited | Subject to Android execution policies |

A receiver can trigger a service or schedule background work, but it should not perform lengthy operations directly.

# 🗁 Debugging Broadcast Receivers

ADB can help inspect and test broadcast behavior.

### 🖆 Send a custom broadcast

```bash
adb shell am broadcast \
  -a com.example.app.ACTION_REFRESH \
  -p com.example.app
```

### 🖆 Send a broadcast with a string extra

```bash
adb shell am broadcast \
  -a com.example.app.ACTION_DATA_UPDATED \
  -p com.example.app \
  --es USERNAME developer
```

### 🖆 Inspect application package information

```bash
adb shell dumpsys package com.example.app
```

### 🖆 Inspect Activity Manager information

```bash
adb shell dumpsys activity broadcasts
```

### 🖆 Monitor receiver logs

```bash
adb logcat -s DataReceiver
```

ADB broadcast commands are useful for testing eligible custom broadcasts. Protected system broadcasts cannot necessarily be simulated through shell commands.

# 🗁 Common Broadcast Receiver Problems

### 🖆 Receiver does not receive a broadcast

Possible causes:

* Incorrect Intent action.
* Receiver not registered.
* Incorrect manifest declaration.
* Android background broadcast restrictions.
* Export configuration prevents delivery.
* Broadcast is protected or restricted.

Recommended approach:

* Verify the action string.
* Check registration timing.
* Inspect manifest configuration.
* Review platform restrictions.
* Test with an eligible custom broadcast.

### 🖆 Receiver causes Application Not Responding

Possible causes:

* Long-running operations inside `onReceive()`.
* Synchronous network requests.
* Blocking database operations.
* Heavy calculations.

Recommended approach:

* Keep `onReceive()` short.
* Use `goAsync()` for limited asynchronous processing.
* Use WorkManager for persistent work.

### 🖆 Duplicate broadcast processing

Possible causes:

* Multiple receiver registrations.
* Receiver registered repeatedly.
* Multiple broadcasts representing the same event.
* Application logic does not handle duplicate events.

Recommended approach:

* Track registration state.
* Unregister receivers appropriately.
* Make event processing idempotent when necessary.

### 🖆 Receiver leaks

Possible causes:

* Context-registered receiver not unregistered.
* Receiver tied to an incorrect lifecycle.
* Long-lived objects retaining Activity references.

Recommended approach:

* Register and unregister using appropriate lifecycle callbacks.
* Use application context only when application-wide registration is intended.
* Avoid retaining Activity instances unnecessarily.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Custom Broadcast Receiver

1. Create a receiver class.
2. Override `onReceive()`.
3. Define a custom broadcast action.
4. Register the receiver dynamically.
5. Send a broadcast from an Activity.
6. Display the received data in Logcat.
7. Unregister the receiver when it is no longer needed.

### 🖆 Exercise: Create a Boot Receiver

1. Create a `BootReceiver` class.
2. Declare `RECEIVE_BOOT_COMPLETED`.
3. Add the receiver to the manifest.
4. Add the `BOOT_COMPLETED` Intent filter.
5. Install the application.
6. Restart the test device or emulator.
7. Inspect the receiver logs.

### 🖆 Exercise: Monitor Battery Events

1. Create a Broadcast Receiver.
2. Register it for an appropriate battery-related broadcast.
3. Read the available Intent extras.
4. Log battery information.
5. Unregister the receiver when monitoring is no longer required.

### 🖆 Exercise: Experiment with Receiver Registration

1. Implement a manifest-declared receiver for an eligible broadcast.
2. Implement a context-registered receiver.
3. Compare their delivery behavior.
4. Test registration and unregistration.
5. Inspect the manifest and runtime registration requirements.

### 🖆 Exercise: Test Broadcast Security

1. Create an internal receiver.
2. Register it as not exported.
3. Send a package-restricted broadcast.
4. Test external delivery behavior.
5. Review the receiver's exported configuration.
6. Verify that untrusted Intent data is validated.

# 🗁 Key Takeaways

* A Broadcast Receiver responds to broadcast messages.
* Broadcasts communicate system and application events.
* Receivers can be declared in the manifest or registered dynamically.
* `onReceive()` is the main receiver callback.
* Broadcast receivers should perform short operations.
* `goAsync()` supports limited asynchronous processing.
* Android restricts many implicit broadcasts.
* Runtime receiver registration requires appropriate export configuration.
* WorkManager is preferable for persistent background work.
* ADB can help test eligible broadcasts and inspect receiver behavior.

# 🗁 Knowledge Check

1. What is a Broadcast Receiver?
2. What is the purpose of `onReceive()`?
3. What is the difference between manifest-declared and context-registered receivers?
4. What is a broadcast Intent?
5. What is the difference between normal and ordered broadcasts?
6. Why should `onReceive()` execute quickly?
7. What does `goAsync()` do?
8. Why are implicit broadcasts restricted?
9. What is the purpose of `RECEIVER_NOT_EXPORTED`?
10. When should WorkManager be used instead of a Broadcast Receiver?
11. How can an application send a custom broadcast?
12. Which ADB command can send a custom broadcast?

**You are ready to move on when:** you can implement manifest-declared and dynamically registered receivers, process custom broadcasts, understand Android broadcast restrictions, and choose the appropriate API for event-driven background work.
