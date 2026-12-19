# Android Crash Analysis

Android crash analysis is the process of investigating application failures that cause an application or one of its processes to terminate unexpectedly.

Crashes can result from programming errors, unhandled exceptions, memory problems, native code failures, lifecycle mistakes, or operating system restrictions.

Android developers use Logcat, stack traces, crash reports, Android Studio, and diagnostic tools to identify the root cause and prevent recurring failures.

# 🗁 Understanding Android Application Crashes

An application crash occurs when an application encounters a failure that prevents it from continuing normal execution.

Android applications commonly experience two major categories of crashes:

* Java or Kotlin runtime crashes.
* Native crashes caused by C or C++ code.

Applications can also become unresponsive without immediately crashing. This is commonly associated with an Application Not Responding (ANR) condition.

### 🖆 Crash analysis objectives

* Identify the crash type.
* Locate the failing application component.
* Understand the exception or signal.
* Analyze the stack trace.
* Determine the root cause.
* Implement a corrective change.
* Reproduce and verify the fix.
* Prevent similar failures.

### 🖆 Crash analysis workflow

```mermaid
flowchart TD
    A[Application Failure] --> B[Collect Crash Information]
    B --> C[Identify Crash Category]
    C --> D[Inspect Exception or Signal]
    D --> E[Analyze Stack Trace]
    E --> F[Locate Application Source]
    F --> G[Determine Root Cause]
    G --> H[Implement Fix]
    H --> I[Reproduce Original Scenario]
    I --> J{Crash Resolved?}
    J -->|No| E
    J -->|Yes| K[Regression Testing]
```

# 🗁 Types of Android Crashes

Android applications can fail in several ways depending on the source of the problem.

### 🖆 Java and Kotlin exceptions

These occur when application code or a library throws an exception that is not handled appropriately.

Examples:

* `NullPointerException`
* `IllegalStateException`
* `IndexOutOfBoundsException`
* `ClassCastException`
* `SecurityException`
* `IllegalArgumentException`

### 🖆 Native crashes

Native crashes occur when native code encounters an unrecoverable error.

Examples:

* Segmentation fault.
* Invalid memory access.
* Heap corruption.
* Native assertion failure.
* Stack overflow.

### 🖆 Application Not Responding

An ANR occurs when an application fails to respond to certain system events within the expected time.

Common causes:

* Main thread blocking.
* Long-running operations.
* Deadlocks.
* Slow synchronous I/O.
* Excessive computation on the UI thread.

### 🖆 Process termination without a conventional crash

Android may terminate application processes because of:

* Memory pressure.
* User actions.
* Background execution restrictions.
* System resource management.
* Force-stop operations.

A process termination is not necessarily an application crash. Developers should distinguish operating-system process management from actual application defects.

# 🗁 Fatal Exceptions

A fatal exception is an unhandled exception that causes the application process to terminate.

Logcat commonly identifies Java and Kotlin fatal crashes using:

```text
FATAL EXCEPTION: main
```

### 🖆 Example fatal exception

```text
FATAL EXCEPTION: main
Process: com.example.app, PID: 1234

java.lang.NullPointerException:
Attempt to invoke virtual method on a null object reference

at com.example.app.MainActivity.onCreate(MainActivity.kt:25)
at android.app.Activity.performCreate(Activity.java:...)
```

### 🖆 Important crash information

| Element | Description |
|---|---|
| FATAL EXCEPTION | Indicates an unhandled fatal exception |
| Thread | Thread where the exception occurred |
| Process | Application package and process ID |
| Exception type | Type of runtime failure |
| Exception message | Description of the failure |
| Stack trace | Method execution path |
| Source location | Class, method, and line number |

### 🖆 Finding fatal exceptions

```bash
adb logcat -s AndroidRuntime
```

Alternatively:

```bash
adb logcat -b crash
```

Inspect the output immediately after reproducing the failure.

# 🗁 NullPointerException Analysis

A `NullPointerException` occurs when code attempts to use a null reference in a way that requires a non-null object.

Kotlin's type system prevents many null-reference errors, but they can still occur through Java interoperability, platform types, explicit assertions, and other unsafe operations.

### 🖆 Example

```kotlin
class UserRepository {

    fun getUsername(): String {

        val username: String? = null

        return username!!
    }
}
```

The non-null assertion operator `!!` throws a `NullPointerException` when the value is null.

### 🖆 Safer implementation

```kotlin
class UserRepository {

    fun getUsername(): String {

        val username: String? = null

        return username ?: "Unknown User"
    }
}
```

### 🖆 NullPointerException investigation

1. Locate the exception in Logcat.
2. Find the first relevant application stack frame.
3. Inspect the source line.
4. Identify the nullable reference.
5. Trace where the reference was assigned.
6. Determine why it became null.
7. Apply appropriate null handling.
8. Reproduce the original scenario.

### 🖆 Null-safety strategies

* Prefer non-null types when null is not a valid state.
* Use safe-call operators.
* Use the Elvis operator.
* Validate external input.
* Avoid unnecessary `!!` assertions.
* Handle Java platform types carefully.
* Define explicit contracts for nullable values.

# 🗁 IllegalStateException Analysis

An `IllegalStateException` occurs when an operation is attempted while an object or component is in an inappropriate state.

### 🖆 Example

```kotlin
class Player {

    private var initialized = false

    fun play() {

        check(initialized) {
            "Player has not been initialized"
        }

        println("Playing audio")
    }
}
```

Calling `play()` before initialization causes an `IllegalStateException`.

### 🖆 Common causes

* Calling methods before initialization.
* Using a closed resource.
* Performing an invalid lifecycle operation.
* Accessing a component in an unsupported state.
* Violating framework API requirements.

### 🖆 Investigation strategy

* Inspect the exception message.
* Identify the operation that failed.
* Review the object's lifecycle.
* Check initialization order.
* Inspect the calling method.
* Validate state transitions.
* Correct the operation sequence.

# 🗁 IndexOutOfBoundsException Analysis

An `IndexOutOfBoundsException` occurs when code accesses a collection or array using an invalid index.

### 🖆 Example

```kotlin
val users = listOf(
    "Alex",
    "Sarah"
)

val user = users[5]
```

The collection contains only two elements, so index `5` is invalid.

### 🖆 Safer implementation

```kotlin
val users = listOf(
    "Alex",
    "Sarah"
)

val user = users.getOrNull(5)

if (user != null) {
    println(user)
} else {
    println("User not found")
}
```

### 🖆 Common causes

* Incorrect loop boundaries.
* Empty collections.
* Incorrect pagination calculations.
* Unexpected API response sizes.
* Incorrect array indexing.

# 🗁 ClassCastException Analysis

A `ClassCastException` occurs when an object is converted to an incompatible type.

### 🖆 Example

```kotlin
val value: Any = "Android"

val number = value as Int
```

The value is a `String`, not an `Int`.

### 🖆 Safer implementation

```kotlin
val value: Any = "Android"

val number = value as? Int

if (number != null) {
    println(number)
}
```

### 🖆 Investigation strategy

* Inspect the runtime object type.
* Review the cast operation.
* Validate external data.
* Inspect generic type assumptions.
* Prefer type-safe APIs.
* Use safe casts where appropriate.

# 🗁 SecurityException Analysis

A `SecurityException` occurs when an application attempts an operation without the required permission or authorization.

### 🖆 Common causes

* Missing runtime permission.
* Missing manifest permission.
* Accessing restricted system resources.
* Incorrect URI access permissions.
* Violating component access restrictions.

### 🖆 Example

```kotlin
try {

    // Perform an operation requiring authorization.

} catch (exception: SecurityException) {

    Log.e(
        "Security",
        "Operation is not authorized",
        exception
    )
}
```

### 🖆 Investigation strategy

1. Identify the restricted operation.
2. Inspect the exception message.
3. Check the manifest declaration.
4. Verify runtime permission state when applicable.
5. Review Android version-specific restrictions.
6. Validate the authorization flow.
7. Test permission denial and approval scenarios.

# 🗁 Analyzing Crash Stack Traces

A stack trace shows the sequence of method calls leading to a failure.

It is one of the most important sources of information during crash analysis.

### 🖆 Example stack trace

```text
java.lang.IllegalStateException: User not available

at com.example.app.UserRepository.getUser(UserRepository.kt:42)
at com.example.app.UserViewModel.loadUser(UserViewModel.kt:28)
at com.example.app.MainActivity.onCreate(MainActivity.kt:35)
```

### 🖆 Reading stack trace frames

**First application frame**

```text
UserRepository.getUser(UserRepository.kt:42)
```

This identifies the application source location associated with the exception.

**Calling method**

```text
UserViewModel.loadUser(UserViewModel.kt:28)
```

This identifies the method that invoked the repository operation.

**Lifecycle entry point**

```text
MainActivity.onCreate(MainActivity.kt:35)
```

This shows that the operation was initiated during Activity creation.

### 🖆 Stack trace analysis workflow

```mermaid
flowchart TD
    A[Read Exception Type] --> B[Read Exception Message]
    B --> C[Find First Application Frame]
    C --> D[Open Source File]
    D --> E[Inspect Reported Line]
    E --> F[Trace Calling Methods]
    F --> G[Identify Invalid State or Operation]
    G --> H[Determine Root Cause]
```

### 🖆 Important stack trace concepts

| Concept | Meaning |
|---|---|
| Stack frame | A method invocation in the execution path |
| Application frame | A frame belonging to application code |
| Framework frame | A frame belonging to Android framework code |
| Root cause | The underlying reason for the failure |
| Caused by | An underlying exception that triggered another exception |
| Suppressed exception | An additional exception attached to another failure |

# 🗁 Analyzing Caused By Exceptions

Exceptions can wrap other exceptions.

The `Caused by` section identifies an underlying failure that led to the current exception.

### 🖆 Example

```text
java.lang.RuntimeException: Unable to load user

at com.example.app.UserRepository.load(UserRepository.kt:30)

Caused by: java.net.UnknownHostException:
Unable to resolve host "api.example.com"

at java.net.InetAddress.lookupHostByName(...)
```

The outer exception describes the application-level failure, while the underlying exception identifies the DNS resolution problem.

### 🖆 Investigation strategy

* Read the top-level exception.
* Find all `Caused by` sections.
* Identify the deepest relevant underlying exception.
* Inspect application frames associated with the failure.
* Determine whether the problem originated in application code, a dependency, or an external service.

# 🗁 Application Not Responding Analysis

An Application Not Responding condition occurs when an application does not respond to certain system events within the expected time.

Android may display a dialog informing the user that the application is not responding.

### 🖆 Common ANR causes

* Long-running operations on the main thread.
* Synchronous network operations.
* Database operations on the main thread.
* Deadlocks.
* Lock contention.
* Excessive computation.
* Blocking waits.
* Slow Binder transactions.

### 🖆 ANR diagnostic information

ANR reports may include:

* Application process information.
* Main thread stack trace.
* Other thread stack traces.
* Thread states.
* System diagnostic information.
* CPU and scheduling information.

### 🖆 ANR investigation workflow

```mermaid
flowchart TD
    A[Application Becomes Unresponsive] --> B[Collect ANR Information]
    B --> C[Inspect Main Thread]
    C --> D[Check Thread State]
    D --> E{Main Thread Blocked?}
    E -->|Yes| F[Inspect Blocking Operation]
    E -->|No| G[Inspect System and Thread Activity]
    F --> H[Identify Long Operation or Deadlock]
    G --> H
    H --> I[Move or Optimize Work]
    I --> J[Retest Responsiveness]
```

### 🖆 Inspecting ANR-related logs

```bash
adb logcat -b events
```

Search for ANR-related messages:

```bash
adb logcat | grep -i "ANR"
```

### 🖆 ANR prevention

* Keep main-thread operations short.
* Perform network operations asynchronously.
* Avoid blocking database operations on the UI thread.
* Use appropriate coroutine dispatchers.
* Avoid unnecessary lock contention.
* Review synchronous Binder calls.
* Use background execution APIs appropriate to the task.

# 🗁 Native Crash Analysis

Native crashes originate in native code, typically written in C or C++.

They may terminate an application process without producing a normal Java or Kotlin exception.

### 🖆 Common native crash signals

| Signal | Description |
|---|---|
| SIGSEGV | Invalid memory access |
| SIGABRT | Process aborted |
| SIGBUS | Invalid memory access related to bus errors |
| SIGFPE | Arithmetic exception |
| SIGILL | Illegal instruction |
| SIGTRAP | Trap or breakpoint-related signal |

### 🖆 Example native crash output

```text
Fatal signal 11 (SIGSEGV), code 1,
fault addr 0x0 in tid 1234

pid: 1234, tid: 1234
>>> com.example.app <<<
```

`SIGSEGV` commonly indicates that native code attempted to access an invalid memory address.

### 🖆 Native crash analysis workflow

```mermaid
flowchart TD
    A[Native Process Crash] --> B[Inspect Logcat]
    B --> C[Identify Fatal Signal]
    C --> D[Collect Tombstone]
    D --> E[Inspect Native Backtrace]
    E --> F[Resolve Symbols]
    F --> G[Locate Native Source]
    G --> H[Fix Memory or Execution Error]
    H --> I[Rebuild and Retest]
```

# 🗁 Tombstone Files

A tombstone is a diagnostic report generated by Android when a native process crashes.

It can contain detailed information about the failure.

### 🖆 Typical tombstone information

* Process and thread identifiers.
* Fatal signal information.
* Fault address.
* Register values.
* Native backtrace.
* Memory mappings.
* Thread information.
* Loaded shared libraries.

### 🖆 Inspecting tombstone information

On supported development devices, native crash information can be collected through system diagnostics.

For example:

```bash
adb shell ls /data/tombstones/
```

Access to tombstone files is restricted and depends on device permissions and Android version.

For debugging workflows, developers can also use Android Studio and supported NDK diagnostic tools to inspect native crash information.

### 🖆 Why tombstones matter

Tombstones help developers investigate:

* Segmentation faults.
* Native memory corruption.
* Invalid pointers.
* Native library failures.
* Native deadlocks.
* Crashes occurring outside managed runtime code.

# 🗁 Native Symbolication

Native crash reports may contain memory addresses rather than readable function names.

Symbolication maps these addresses to function names and source locations using debug symbols.

### 🖆 Common native debugging tools

| Tool | Purpose |
|---|---|
| `ndk-stack` | Symbolicates Android native crash stack traces |
| `llvm-symbolizer` | Resolves native addresses using debug symbols |
| LLDB | Debugs native application execution |
| NDK debug symbols | Provide function and source information |

### 🖆 Example ndk-stack usage

```bash
$ANDROID_NDK_HOME/ndk-stack \
  -sym app/build/intermediates/cxx/Debug/ \
  -dump tombstone.txt
```

The symbol directory must contain matching debug symbols for the crashed application build. The actual build output directory depends on the project's NDK configuration.

### 🖆 Symbolication workflow

```mermaid
flowchart TD
    A[Native Crash Address] --> B[Obtain Matching Debug Symbols]
    B --> C[Run Symbolication Tool]
    C --> D[Resolve Function Names]
    D --> E[Resolve Source Locations]
    E --> F[Inspect Native Source Code]
```

# 🗁 Out of Memory Crashes

An Out of Memory condition occurs when an application cannot allocate the memory it requires.

Android applications operate under memory constraints, and the available memory depends on the device and operating system.

### 🖆 Common causes

* Large image allocations.
* Unreleased references.
* Memory leaks.
* Excessive caching.
* Large collections.
* Unbounded background operations.
* Native memory allocation problems.

### 🖆 Example: Large memory allocation

```kotlin
val largeArray = ByteArray(1024 * 1024 * 500)
```

This attempts to allocate approximately 500 MiB of memory, which may exceed the available application heap.

### 🖆 Investigating memory problems

Use Android Studio Memory Profiler to inspect:

* Java and Kotlin heap allocations.
* Object counts.
* Memory usage over time.
* Garbage collection activity.
* Heap dumps.
* Retained objects.

For native allocations, inspect native memory profiling information and appropriate NDK diagnostics.

### 🖆 Memory analysis workflow

```mermaid
flowchart TD
    A[Memory Problem] --> B[Capture Memory Profile]
    B --> C[Inspect Heap Usage]
    C --> D[Identify Large Allocations]
    D --> E[Inspect Object References]
    E --> F[Identify Retained Objects]
    F --> G[Correct Allocation or Lifecycle]
    G --> H[Verify Memory Usage]
```

# 🗁 Debugging Crashes with Android Studio

Android Studio provides several tools for crash investigation.

### 🖆 Logcat

Use Logcat to inspect:

* Fatal exceptions.
* Error messages.
* Runtime stack traces.
* Native crash messages.
* Application lifecycle events.

### 🖆 App Inspection

Android Studio provides inspection tools for examining application data and supported runtime resources.

### 🖆 Memory Profiler

Use Memory Profiler to investigate:

* Heap allocations.
* Memory usage.
* Retained objects.
* Potential memory leaks.

### 🖆 CPU Profiler

Use CPU Profiler to inspect:

* CPU utilization.
* Method execution.
* Thread activity.
* Performance bottlenecks.

### 🖆 Layout Inspector

Use Layout Inspector to examine the running application UI hierarchy and investigate layout-related problems.

### 🖆 Android Studio diagnostic tools

| Tool | Main purpose |
|---|---|
| Logcat | Runtime logs and crash messages |
| Debugger | Execution and state inspection |
| Memory Profiler | Memory analysis |
| CPU Profiler | CPU and execution analysis |
| Layout Inspector | UI hierarchy inspection |
| Network Inspector | Supported network request inspection |

# 🗁 Crash Reports and Crash Analytics

Production applications need reliable mechanisms for collecting and analyzing crash information.

Crash reporting systems help developers understand failures occurring on real devices.

### 🖆 Information commonly collected

* Exception type.
* Exception message.
* Stack trace.
* Application version.
* Android version.
* Device model.
* Operating system information.
* Crash timestamp.
* Breadcrumb events.
* Relevant application state.

Collection depends on the crash-reporting system and configured privacy policies.

### 🖆 Crash analytics workflow

```mermaid
flowchart TD
    A[Production Application] --> B[Crash Occurs]
    B --> C[Crash Reporting System]
    C --> D[Collect Diagnostic Data]
    D --> E[Group Similar Crashes]
    E --> F[Prioritize Failures]
    F --> G[Investigate Root Cause]
    G --> H[Release Fix]
    H --> I[Monitor Crash Trends]
```

### 🖆 Common crash analytics metrics

| Metric | Description |
|---|---|
| Crash count | Total recorded crash events |
| Crash-free users | Users who did not experience a crash |
| Crash-free sessions | Sessions without a recorded crash |
| Affected users | Number of users affected |
| Crash rate | Proportion of relevant sessions or users with crashes |
| Crash frequency | How often a crash occurs |
| First occurrence | When a crash was first observed |
| Last occurrence | When a crash was last observed |

### 🖆 Crash prioritization

Prioritize crashes based on:

* Number of affected users.
* Crash frequency.
* Severity of the failure.
* Criticality of the affected feature.
* Whether the crash prevents application startup.
* Whether the crash affects recent releases.

# 🗁 R8 and Obfuscated Crash Analysis

Android release builds may use R8 to shrink, optimize, and obfuscate application code.

Obfuscation can rename classes and methods, making crash stack traces difficult to interpret.

### 🖆 Example obfuscated stack trace

```text
java.lang.NullPointerException

at a.b.c(SourceFile:15)
at a.d.e(SourceFile:42)
```

The original method and class names are no longer visible.

### 🖆 Mapping files

R8 generates a mapping file that connects obfuscated names to their original names.

Typical location:

```text
app/build/outputs/mapping/release/mapping.txt
```

### 🖆 Deobfuscation process

1. Identify the affected application version.
2. Locate the exact mapping file generated for that build.
3. Obtain the obfuscated crash stack trace.
4. Use the matching mapping file to deobfuscate the trace.
5. Identify the original application methods.
6. Inspect the corresponding source code.
7. Fix and verify the issue.

### 🖆 Important considerations

* Mapping files must match the exact application build.
* Different releases may produce different mappings.
* Keep mapping files securely archived.
* Preserve version information with crash reports.
* Do not assume mapping files from another release will produce accurate results.

# 🗁 Crash Analysis with ADB

ADB provides useful commands for collecting crash-related information.

### 🖆 Display connected devices

```bash
adb devices
```

### 🖆 Display crash buffer

```bash
adb logcat -b crash
```

### 🖆 Filter Android runtime messages

```bash
adb logcat -s AndroidRuntime
```

### 🖆 Search for fatal exceptions

```bash
adb logcat | grep -E "FATAL EXCEPTION|AndroidRuntime"
```

### 🖆 Capture all available logs

```bash
adb logcat -d > crash-report.log
```

### 🖆 Capture logs continuously

```bash
adb logcat > application-debug.log
```

### 🖆 Inspect application process

```bash
adb shell pidof com.example.app
```

### 🖆 Inspect process information

```bash
adb shell ps -A | grep com.example.app
```

### 🖆 Inspect system memory information

```bash
adb shell dumpsys meminfo com.example.app
```

These commands provide diagnostic information, but the available output depends on Android version, device configuration, and permissions.

# 🗁 Common Crash Analysis Mistakes

### 🖆 Fixing the wrong stack trace frame

Developers sometimes inspect only the last line of a stack trace.

The actual failure may be in the first relevant application frame or an underlying exception.

**Better approach:** Analyze the complete exception and stack trace, including `Caused by` sections.

### 🖆 Treating every process termination as a crash

Android can terminate processes for resource management and user actions.

**Better approach:** Determine whether the process experienced a fatal exception, native crash, ANR, or normal system termination.

### 🖆 Ignoring device-specific failures

A crash may occur only on certain Android versions or hardware configurations.

**Better approach:** Compare affected devices, Android versions, application versions, and runtime conditions.

### 🖆 Ignoring release-only crashes

Debug and release builds can behave differently.

**Better approach:** Reproduce the problem using a release-equivalent build and inspect the correct mapping files.

### 🖆 Making changes without reproducing the problem

Unverified fixes may hide symptoms without addressing the underlying cause.

**Better approach:** Reproduce the original failure, implement a targeted correction, and repeat the same test.

### 🖆 Logging sensitive information

Crash reports may contain application data and diagnostic context.

**Better approach:** Sanitize sensitive information before collecting or transmitting crash reports.

# 🗁 Crash Prevention Best Practices

* Validate application input.
* Handle expected exceptions.
* Avoid unnecessary force-unwrapping with `!!`.
* Keep long-running operations off the main thread.
* Manage Activity and Fragment lifecycles correctly.
* Avoid retaining destroyed UI components.
* Use structured concurrency for asynchronous operations.
* Validate permissions before restricted operations.
* Manage native memory carefully.
* Test low-memory scenarios.
* Test different Android versions and device configurations.
* Preserve R8 mapping files for release builds.
* Monitor production crash trends.
* Add regression tests for previously fixed failures.
* Investigate recurring crashes instead of repeatedly suppressing their symptoms.

# 🗁 Practical Exercises

### 🖆 Exercise: NullPointerException Investigation

1. Create a Kotlin function that uses a nullable variable.
2. Force an unsafe null assertion.
3. Run the application.
4. Capture the fatal exception in Logcat.
5. Locate the source line.
6. Replace unsafe access with appropriate null handling.
7. Reproduce the original scenario.
8. Verify that the application no longer crashes.

### 🖆 Exercise: Stack Trace Analysis

1. Create multiple methods that call each other.
2. Trigger an exception in the final method.
3. Capture the stack trace.
4. Identify the exception type.
5. Locate the first application frame.
6. Follow the calling methods.
7. Determine the root cause.
8. Document the execution path.

### 🖆 Exercise: ANR Investigation

1. Create a test operation that blocks the main thread.
2. Run the application.
3. Observe its responsiveness.
4. Collect available ANR diagnostic information.
5. Inspect the main thread.
6. Identify the blocking operation.
7. Move the work to an appropriate background context.
8. Verify UI responsiveness.

### 🖆 Exercise: Native Crash Investigation

1. Create a small Android NDK project.
2. Introduce a controlled native memory access error.
3. Run the application.
4. Capture the native crash output.
5. Identify the fatal signal.
6. Inspect available tombstone information.
7. Resolve the native stack using matching symbols.
8. Correct the native code.
9. Rebuild and test.

### 🖆 Exercise: Memory Failure Investigation

1. Create an application that allocates large objects.
2. Run the application.
3. Observe memory usage.
4. Capture a memory profile.
5. Inspect large allocations.
6. Identify retained references.
7. Correct the memory management problem.
8. Compare memory usage before and after the correction.

### 🖆 Exercise: Release Crash Deobfuscation

1. Enable release code shrinking and obfuscation.
2. Build the application.
3. Reproduce a controlled crash.
4. Capture the obfuscated stack trace.
5. Locate the matching mapping file.
6. Deobfuscate the trace.
7. Identify the original source method.
8. Correct the problem.

# 🗁 Key Takeaways

* Crash analysis identifies the causes of unexpected application termination.
* Java and Kotlin crashes commonly involve unhandled exceptions.
* Native crashes involve failures in native execution.
* ANRs occur when an application fails to respond within expected time limits.
* Stack traces identify the execution path leading to failures.
* `Caused by` sections reveal underlying exceptions.
* Tombstones provide native crash diagnostics.
* Native symbolication maps crash addresses to source information.
* Memory profiling helps investigate allocation failures and leaks.
* R8 mapping files are essential for interpreting obfuscated release stack traces.
* Crash analytics helps prioritize production failures.
* Reproducing and verifying failures is essential for reliable fixes.

# 🗁 Knowledge Check

1. What is Android crash analysis?
2. What is the difference between a Java/Kotlin crash and a native crash?
3. What does `FATAL EXCEPTION` indicate?
4. What commonly causes a `NullPointerException`?
5. What is an `IllegalStateException`?
6. What causes an `IndexOutOfBoundsException`?
7. What information does a crash stack trace provide?
8. What is the purpose of a `Caused by` section?
9. What is an ANR?
10. Why should long-running operations not execute on the main thread?
11. What is a native crash signal?
12. What does `SIGSEGV` indicate?
13. What is a tombstone file?
14. What is native symbolication?
15. How can Android Studio Memory Profiler help investigate crashes?
16. Why are R8 mapping files important?
17. How can ADB collect crash-related logs?
18. Why is every process termination not necessarily a crash?
19. What information can crash analytics provide?
20. Why should a crash fix be verified through regression testing?

**You are ready to move on when:** you can distinguish Java/Kotlin crashes, native crashes, and ANRs; interpret stack traces; investigate memory failures; analyze obfuscated release crashes; and identify root causes systematically.
