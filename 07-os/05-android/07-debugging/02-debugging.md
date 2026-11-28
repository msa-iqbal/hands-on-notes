# Android Application Debugging

Android application debugging is the process of identifying, analyzing, and fixing defects in application code and runtime behavior.

Android developers use debugging tools to investigate unexpected results, crashes, incorrect state changes, lifecycle problems, network failures, and performance-related issues.

Android Studio provides an integrated debugging environment that supports breakpoints, variable inspection, execution control, call stack analysis, and thread monitoring.

# 🗁 Understanding Android Debugging

Debugging helps developers understand how an application executes and why a particular operation produces an unexpected result.

### 🖆 Common debugging objectives

* Identify application crashes.
* Locate incorrect program logic.
* Inspect variable values.
* Trace method execution.
* Investigate lifecycle problems.
* Diagnose asynchronous operations.
* Analyze network requests.
* Detect resource and state-management problems.
* Verify application behavior after code changes.

### 🖆 Debugging workflow

```mermaid
flowchart TD
    A[Identify Application Problem] --> B[Reproduce the Problem]
    B --> C[Collect Diagnostic Information]
    C --> D[Locate Suspected Code]
    D --> E[Set Breakpoints]
    E --> F[Run Debugger]
    F --> G[Inspect Execution and State]
    G --> H[Identify Root Cause]
    H --> I[Implement Fix]
    I --> J[Test Again]
    J --> K{Problem Resolved?}
    K -->|No| D
    K -->|Yes| L[Verify and Document]
```

# 🗁 Android Studio Debugger

Android Studio includes a debugger that allows developers to inspect application execution while the application is running.

### 🖆 Debugger capabilities

| Capability | Description |
|---|---|
| Breakpoints | Pause execution at selected source locations |
| Variable inspection | Examine current variable values |
| Watches | Monitor selected expressions |
| Step Over | Execute the current line without entering called methods |
| Step Into | Enter a method call |
| Step Out | Finish the current method and return to its caller |
| Resume | Continue execution |
| Call stack | Inspect the sequence of method calls |
| Thread inspection | Examine application threads |
| Evaluate Expression | Evaluate expressions during a debugging session |

### 🖆 Starting a debugging session

1. Open the Android project in Android Studio.
2. Connect an emulator or physical device.
3. Select the application run configuration.
4. Click the Debug action.
5. Wait for the debugger to attach.
6. Trigger the code path you want to investigate.
7. Inspect the debugger panels.

### 🖆 Debugging architecture

```mermaid
flowchart TD
    A[Android Studio] --> B[Debugger]
    B --> C[Debug Connection]
    C --> D[Android Application Process]
    D --> E[Application Threads]
    E --> F[Executing Code]
    F --> G[Variables and Call Stack]
    G --> H[Debugger Interface]
```

# 🗁 Breakpoints

A breakpoint is a marker that instructs the debugger to pause application execution when a specific condition is met.

Breakpoints allow developers to inspect the application state at an exact point in execution.

### 🖆 Setting a breakpoint

1. Open a source file.
2. Locate the line you want to inspect.
3. Click the editor gutter beside that line.
4. A breakpoint marker appears.
5. Start the application in debugging mode.
6. Execute the relevant code path.
7. Execution pauses when the breakpoint is reached.

### 🖆 Breakpoint example

```kotlin
fun calculateTotal(price: Double, quantity: Int): Double {

    val subtotal = price * quantity

    val tax = subtotal * 0.15

    val total = subtotal + tax

    return total
}
```

Set a breakpoint on:

```kotlin
val total = subtotal + tax
```

When execution pauses, inspect:

* `price`
* `quantity`
* `subtotal`
* `tax`

This helps verify whether the calculation uses the expected values.

### 🖆 Breakpoint types

| Type | Description |
|---|---|
| Line breakpoint | Pauses at a specific source line |
| Conditional breakpoint | Pauses only when a condition evaluates to true |
| Exception breakpoint | Pauses when a selected exception is thrown |
| Method breakpoint | Targets method entry or exit, where supported |
| Field watchpoint | Detects field access or modification, where supported |

### 🖆 Conditional breakpoints

A conditional breakpoint pauses execution only when a specified expression is true.

Example condition:

```kotlin
quantity > 10
```

This is useful when investigating problems that occur only with particular input values.

### 🖆 Managing breakpoints

Android Studio allows developers to:

* Enable or disable breakpoints.
* Remove individual breakpoints.
* Edit breakpoint conditions.
* Configure logging behavior.
* Manage all breakpoints from the breakpoint dialog.

# 🗁 Step-by-Step Debugging

Android Studio provides execution controls for examining program flow.

### 🖆 Step Over

Step Over executes the current line and moves to the next executable line.

If the current line calls another method, the debugger executes that method without entering its implementation.

```kotlin
val result = calculateTotal(100.0, 2)

println(result)
```

Using Step Over on the first line executes `calculateTotal()` and pauses at the next line.

### 🖆 Step Into

Step Into enters a method call so the developer can inspect its internal execution.

```kotlin
val result = calculateTotal(100.0, 2)
```

Using Step Into on this line moves into `calculateTotal()`.

### 🖆 Step Out

Step Out continues execution until the current method finishes and returns to its caller.

### 🖆 Resume Program

Resume continues application execution until another breakpoint or debugger event is reached.

### 🖆 Execution control comparison

| Operation | Behavior |
|---|---|
| Resume | Continue execution |
| Step Over | Execute current line without entering called methods |
| Step Into | Enter a called method |
| Step Out | Finish the current method |
| Run to Cursor | Continue execution until the selected source line |
| Pause Program | Pause the running application |

### 🖆 Execution flow

```mermaid
flowchart TD
    A[Execution Paused] --> B{Select Debug Action}
    B -->|Step Over| C[Execute Current Line]
    B -->|Step Into| D[Enter Called Method]
    B -->|Step Out| E[Return to Caller]
    B -->|Resume| F[Continue Application]
    C --> G[Inspect State]
    D --> G
    E --> G
    G --> B
    F --> H[Next Breakpoint or Completion]
```

# 🗁 Inspecting Variables

Variable inspection allows developers to examine the current values of variables while execution is paused.

### 🖆 Local variables

Local variables are declared inside methods or code blocks.

```kotlin
fun calculateDiscount(price: Double): Double {

    val discountRate = 0.10

    val discount = price * discountRate

    val finalPrice = price - discount

    return finalPrice
}
```

When execution pauses, inspect:

| Variable | Example value |
|---|---:|
| `price` | 1000.0 |
| `discountRate` | 0.10 |
| `discount` | 100.0 |
| `finalPrice` | 900.0 |

### 🖆 Object inspection

Developers can expand object variables to inspect their properties.

```kotlin
data class User(
    val id: Int,
    val name: String,
    val email: String
)

val user = User(
    id = 1,
    name = "Alex",
    email = "alex@example.com"
)
```

The debugger can display the object's field values.

### 🖆 Collection inspection

Collections can also be expanded in the debugger.

```kotlin
val users = listOf(
    "Alex",
    "Sarah",
    "John"
)
```

Inspect:

* Collection size.
* Individual elements.
* Current collection state.
* Nested objects.

### 🖆 Inspecting null values

```kotlin
var username: String? = null

if (username == null) {
    println("Username is missing")
}
```

Inspecting nullable variables is useful when investigating null-related failures.

# 🗁 Watches and Expression Evaluation

Watches allow developers to monitor selected variables or expressions during a debugging session.

### 🖆 Adding a watch

1. Start a debugging session.
2. Pause execution at a breakpoint.
3. Open the Variables or Watches panel.
4. Add an expression.
5. Inspect its evaluated value.

### 🖆 Example watch expressions

```kotlin
price * quantity
```

```kotlin
user.name
```

```kotlin
items.size
```

```kotlin
isLoggedIn && user != null
```

### 🖆 Evaluate Expression

Evaluate Expression allows developers to evaluate expressions while execution is paused.

Example:

```kotlin
subtotal + tax
```

The debugger evaluates the expression using the current execution context.

Expression evaluation is useful for inspecting calculated values without permanently modifying application source code.

# 🗁 Call Stack Analysis

The call stack represents the active sequence of method calls leading to the current execution point.

It helps developers understand how a particular method was reached.

### 🖆 Example

```kotlin
class MainActivity : AppCompatActivity() {

    fun loadUser() {
        val repository = UserRepository()
        repository.getUser()
    }
}

class UserRepository {

    fun getUser() {
        validateUser()
    }

    private fun validateUser() {
        println("Validating user")
    }
}
```

### 🖆 Call stack representation

```mermaid
flowchart TD
    A[MainActivity.loadUser] --> B[UserRepository.getUser]
    B --> C[UserRepository.validateUser]
    C --> D[Current Execution Point]
```

### 🖆 Understanding call stack frames

A stack frame contains information about a method invocation, including:

* Method name.
* Class or object.
* Source location.
* Local variables.
* Calling context.

### 🖆 Why call stack analysis matters

* Identifies the method that initiated an operation.
* Reveals unexpected method execution paths.
* Helps trace recursive calls.
* Locates the origin of an exception.
* Explains how a particular application state was reached.

# 🗁 Thread Debugging

Android applications use multiple threads to perform different operations.

The main thread handles UI-related operations, while background threads perform work that should not block the interface.

### 🖆 Common Android threads

| Thread | Purpose |
|---|---|
| Main thread | Processes UI events and rendering-related work |
| Worker thread | Performs background operations |
| Binder thread | Handles incoming Binder transactions |
| RenderThread | Performs rendering-related work |
| Coroutine execution thread | Executes coroutine work according to its dispatcher |

### 🖆 Thread inspection

Android Studio allows developers to inspect application threads during a debugging session.

Useful information includes:

* Thread names.
* Thread states.
* Current execution locations.
* Stack traces.
* Suspended threads.
* Blocked threads.

### 🖆 Thread execution example

```mermaid
flowchart TD
    A[Android Application] --> B[Main Thread]
    A --> C[Worker Thread]
    A --> D[Binder Threads]
    A --> E[RenderThread]
    B --> F[UI Events]
    C --> G[Background Operations]
    D --> H[IPC Communication]
    E --> I[Rendering Operations]
```

### 🖆 Main thread blocking

Long-running operations on the main thread can make an application unresponsive.

```kotlin
button.setOnClickListener {

    Thread.sleep(5000)

    textView.text = "Completed"
}
```

This example blocks the main thread for five seconds.

A better implementation performs long-running work in the background and updates the UI on the main thread.

```kotlin
lifecycleScope.launch {

    val result = withContext(Dispatchers.IO) {
        performLongRunningOperation()
    }

    textView.text = result
}
```

The example assumes the required lifecycle and coroutine dependencies are configured.

# 🗁 Debugging Android Lifecycle Problems

Android components have lifecycle states managed by the operating system.

Incorrect lifecycle assumptions can produce unexpected application behavior.

### 🖆 Common lifecycle problems

* Accessing a destroyed Activity.
* Updating a UI after an Activity has stopped.
* Retaining an Activity through a long-lived reference.
* Performing operations during an inappropriate lifecycle state.
* Losing state during configuration changes.
* Incorrectly managing background work.

### 🖆 Example: Lifecycle logging

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d("Lifecycle", "onCreate")
    }

    override fun onStart() {
        super.onStart()
        Log.d("Lifecycle", "onStart")
    }

    override fun onResume() {
        super.onResume()
        Log.d("Lifecycle", "onResume")
    }

    override fun onPause() {
        super.onPause()
        Log.d("Lifecycle", "onPause")
    }

    override fun onStop() {
        super.onStop()
        Log.d("Lifecycle", "onStop")
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d("Lifecycle", "onDestroy")
    }
}
```

### 🖆 Lifecycle debugging workflow

```mermaid
flowchart TD
    A[Identify Lifecycle Problem] --> B[Inspect Lifecycle Callbacks]
    B --> C[Review Logcat]
    C --> D[Set Breakpoints]
    D --> E[Inspect Component State]
    E --> F[Reproduce Navigation or Configuration Change]
    F --> G[Verify Lifecycle Behavior]
    G --> H[Correct Lifecycle Management]
```

# 🗁 Debugging Network Operations

Network debugging helps developers investigate communication between Android applications and remote services.

### 🖆 Common network problems

* DNS resolution failures.
* Connection timeouts.
* Connection refused.
* TLS certificate failures.
* Invalid HTTP responses.
* Authentication failures.
* Incorrect request parameters.
* Unexpected response data.

### 🖆 Inspecting network execution

```kotlin
suspend fun loadUser() {

    Log.d("Network", "Starting user request")

    try {

        val response = api.getUser()

        Log.d("Network", "Response received")

    } catch (exception: Exception) {

        Log.e(
            "Network",
            "Request failed",
            exception
        )
    }
}
```

### 🖆 Network debugging process

```mermaid
flowchart TD
    A[Network Request] --> B[Inspect Request Parameters]
    B --> C[Inspect Connection]
    C --> D[Inspect HTTP Response]
    D --> E{Request Successful?}
    E -->|Yes| F[Validate Response Data]
    E -->|No| G[Inspect Exception]
    G --> H[Identify Network Failure]
    H --> I[Correct Configuration or Logic]
```

Use Android Studio's debugger, Logcat, and appropriate network inspection tools together when investigating complex communication problems.

# 🗁 Debugging Database Operations

Database debugging helps identify incorrect queries, transaction problems, and persistence failures.

### 🖆 Common database problems

* Incorrect SQL statements.
* Missing database tables.
* Invalid database migrations.
* Constraint violations.
* Unexpected query results.
* Incorrect transaction handling.
* Database access from inappropriate execution contexts.

### 🖆 Example

```kotlin
fun saveUser(user: User) {

    try {

        Log.d("Database", "Saving user: ${user.id}")

        // Execute database insert operation.

        Log.i("Database", "User saved successfully")

    } catch (exception: Exception) {

        Log.e(
            "Database",
            "Unable to save user",
            exception
        )
    }
}
```

### 🖆 Database debugging workflow

1. Reproduce the database problem.
2. Inspect Logcat messages.
3. Identify the failing database operation.
4. Inspect input values.
5. Inspect the SQL statement or repository operation.
6. Check transaction behavior.
7. Review database schema and migrations.
8. Verify the corrected operation.

# 🗁 Debugging Kotlin Coroutines

Kotlin coroutines introduce asynchronous execution and suspension points.

Debugging coroutine-based code requires understanding coroutine context, dispatchers, suspension, cancellation, and structured concurrency.

### 🖆 Coroutine example

```kotlin
lifecycleScope.launch {

    try {

        val user = withContext(Dispatchers.IO) {
            repository.loadUser()
        }

        textView.text = user.name

    } catch (exception: Exception) {

        Log.e(
            "Coroutine",
            "Unable to load user",
            exception
        )
    }
}
```

### 🖆 Important debugging concepts

| Concept | Debugging significance |
|---|---|
| Coroutine scope | Defines coroutine lifecycle |
| Dispatcher | Determines execution context |
| Suspension point | Indicates where coroutine execution may suspend |
| Cancellation | Stops work when the coroutine is cancelled |
| Coroutine context | Contains execution and lifecycle information |
| Exception propagation | Determines how failures reach handlers |

### 🖆 Coroutine debugging in Android Studio

Android Studio provides coroutine-related debugging support when compatible Kotlin and debugger versions are used.

Developers can inspect:

* Active coroutines.
* Coroutine states.
* Coroutine creation points.
* Coroutine execution context.
* Suspended coroutine information.
* Coroutine stack traces.

### 🖆 Coroutine execution flow

```mermaid
flowchart TD
    A[Launch Coroutine] --> B[Select Dispatcher]
    B --> C[Execute Coroutine]
    C --> D{Suspension Required?}
    D -->|Yes| E[Suspend Coroutine]
    E --> F[Wait for Result]
    F --> G[Resume Coroutine]
    G --> C
    D -->|No| H[Complete Coroutine]
```

# 🗁 Debugging Jetpack Compose

Jetpack Compose introduces a declarative UI model in which the interface is described through composable functions.

Debugging Compose applications involves inspecting recomposition, state changes, layout behavior, and UI interactions.

### 🖆 Common Compose problems

* Unexpected recomposition.
* Incorrect state updates.
* Missing UI elements.
* Incorrect layout constraints.
* State not surviving recreation.
* Incorrect side-effect handling.
* Infinite recomposition caused by unstable state updates.

### 🖆 Example

```kotlin
@Composable
fun CounterScreen() {

    var count by remember {
        mutableIntStateOf(0)
    }

    Column {

        Text(
            text = "Count: $count"
        )

        Button(
            onClick = {
                count++
            }
        ) {
            Text("Increment")
        }
    }
}
```

### 🖆 Compose debugging tools

| Tool | Purpose |
|---|---|
| Compose Preview | Inspect composables without launching the full application |
| Layout Inspector | Inspect the running UI hierarchy |
| Recomposition information | Investigate recomposition behavior |
| Logcat | Inspect application messages and exceptions |
| Debugger | Inspect state and execution |
| Compose UI tests | Verify UI behavior |

### 🖆 Compose debugging workflow

```mermaid
flowchart TD
    A[Compose UI Problem] --> B[Reproduce UI State]
    B --> C[Inspect Composable]
    C --> D[Inspect State Values]
    D --> E[Review Recomposition]
    E --> F[Inspect Layout]
    F --> G[Correct State or Layout Logic]
    G --> H[Verify UI Behavior]
```

# 🗁 Debugging Native Android Code

Android applications may include native C or C++ code through the Android Native Development Kit.

Native debugging is different from debugging Kotlin or Java code because it involves native execution, memory management, and native stack traces.

### 🖆 Common native problems

* Segmentation faults.
* Invalid memory access.
* Buffer overflows.
* Memory corruption.
* Native resource leaks.
* Deadlocks.
* Native library loading failures.

### 🖆 Native debugging tools

| Tool | Purpose |
|---|---|
| LLDB | Native code debugging |
| Android Studio Native Debugger | Inspect native application execution |
| Logcat | Inspect native diagnostic messages |
| Tombstones | Store native crash diagnostic information |
| AddressSanitizer | Detect certain memory errors |
| Android NDK | Build and develop native Android components |

### 🖆 Native debugging workflow

```mermaid
flowchart TD
    A[Native Application Failure] --> B[Inspect Logcat]
    B --> C[Locate Native Crash]
    C --> D[Inspect Tombstone]
    D --> E[Analyze Native Stack]
    E --> F[Attach Native Debugger]
    F --> G[Inspect Memory and Execution]
    G --> H[Fix Native Code]
    H --> I[Rebuild and Retest]
```

# 🗁 Debugging Release Builds

Debugging release builds is important because application behavior may differ between debug and release configurations.

Release builds can introduce:

* Code shrinking.
* Resource optimization.
* Code obfuscation.
* Different build-time configuration.
* Different logging behavior.
* Optimization-related behavior changes.

### 🖆 Debugging release-related problems

1. Reproduce the problem using a release-equivalent build.
2. Inspect available application logs.
3. Review build configuration.
4. Check code shrinking and obfuscation settings.
5. Obtain the corresponding mapping file when applicable.
6. Deobfuscate stack traces.
7. Inspect native symbols when investigating native crashes.
8. Verify the corrected release build.

### 🖆 ProGuard and R8 mapping

R8 can rename application classes and methods during optimization.

The mapping file helps translate obfuscated stack traces into their original source names.

Typical mapping file location:

```text
app/build/outputs/mapping/release/mapping.txt
```

The exact output location depends on the build configuration.

Keep the mapping file associated with the exact release build so that crash reports can be deobfuscated correctly.

# 🗁 Debugging Android Emulator and Physical Devices

Android applications can be debugged on both emulators and physical devices.

### 🖆 Emulator debugging

Useful for:

* Testing different Android versions.
* Testing screen sizes and densities.
* Simulating device configurations.
* Reproducing certain lifecycle and resource conditions.
* Inspecting application behavior in controlled environments.

### 🖆 Physical device debugging

Useful for:

* Testing actual hardware behavior.
* Investigating manufacturer-specific differences.
* Testing sensors and peripherals.
* Investigating device-specific performance.
* Reproducing problems that do not occur in emulators.

### 🖆 Device debugging comparison

| Area | Emulator | Physical Device |
|---|---|---|
| Android version testing | Multiple virtual configurations | Installed device version |
| Hardware behavior | Simulated | Actual hardware |
| Sensors | Simulated or limited | Real sensors |
| Performance | Host-dependent | Device-dependent |
| USB debugging | Through emulator connection | Through USB or supported wireless debugging |
| Manufacturer-specific behavior | Limited | Available |

# 🗁 Common Debugging Problems

### 🖆 Breakpoint is not reached

Possible causes:

* Incorrect code path.
* Breakpoint placed on a non-executable line.
* Application running a different build.
* Source code does not match the installed binary.
* Breakpoint disabled.
* Debugger not attached to the correct process.

Recommended approach:

1. Verify the selected application process.
2. Confirm the current build.
3. Check breakpoint activation.
4. Verify the execution path.
5. Rebuild and restart the application if necessary.

### 🖆 Debugger does not attach

Possible causes:

* Incorrect run configuration.
* Device connection problem.
* Application process unavailable.
* Debugging not enabled for the selected build.
* ADB connection problem.

Recommended approach:

```bash
adb devices
```

Inspect the device connection and confirm that the correct device is available.

### 🖆 Variables cannot be inspected

Possible causes:

* Execution is not paused.
* Variable is outside its scope.
* Compiler optimization changed the generated code.
* Source information is unavailable.
* Debug symbols are missing.

Recommended approach:

* Pause at an appropriate breakpoint.
* Inspect variables within their valid scope.
* Use a compatible debug build.
* Verify source and binary consistency.

### 🖆 Application becomes unresponsive during debugging

Possible causes:

* Main thread blocked.
* Deadlock.
* Infinite loop.
* Long-running synchronous operation.
* Excessive logging or debugger overhead.

Recommended approach:

* Inspect thread states.
* Review the main thread stack.
* Check synchronization operations.
* Identify long-running tasks.
* Move appropriate work off the main thread.

# 🗁 Debugging Best Practices

* Reproduce problems before changing code.
* Start with a clear problem statement.
* Use breakpoints at meaningful execution points.
* Inspect variables instead of guessing their values.
* Follow the call stack to understand execution paths.
* Use conditional breakpoints for specific scenarios.
* Combine the debugger with Logcat.
* Inspect thread states when investigating concurrency problems.
* Test lifecycle transitions and configuration changes.
* Verify behavior on both emulators and physical devices.
* Use release-equivalent builds when investigating production-only problems.
* Keep debugging information associated with the correct application build.
* Remove temporary diagnostic code when it is no longer required.

# 🗁 Practical Exercises

### 🖆 Exercise: Breakpoint Fundamentals

1. Create a Kotlin function that calculates a total price.
2. Add a breakpoint inside the function.
3. Run the application in debugging mode.
4. Trigger the function.
5. Inspect local variables.
6. Use Step Over.
7. Use Step Into on another method call.
8. Use Step Out.
9. Resume execution.

### 🖆 Exercise: Conditional Breakpoints

1. Create a loop that processes multiple user records.
2. Set a breakpoint inside the loop.
3. Add a condition that checks a particular record ID.
4. Run the application.
5. Confirm that execution pauses only when the condition is satisfied.

### 🖆 Exercise: Call Stack Analysis

1. Create three methods that call each other.
2. Set a breakpoint in the final method.
3. Start debugging.
4. Inspect the call stack.
5. Navigate through the stack frames.
6. Identify the original method that initiated the operation.

### 🖆 Exercise: Main Thread Investigation

1. Create a button click listener.
2. Add a temporary long-running operation.
3. Run the application.
4. Observe the UI response.
5. Pause execution using the debugger.
6. Inspect the main thread.
7. Move the operation to an appropriate background execution context.
8. Verify that the UI remains responsive.

### 🖆 Exercise: Coroutine Debugging

1. Create a coroutine-based repository operation.
2. Add a breakpoint before the suspension point.
3. Add another breakpoint after the suspension point.
4. Execute the operation.
5. Inspect coroutine state and dispatcher context.
6. Test cancellation.
7. Verify exception handling.

### 🖆 Exercise: Compose State Debugging

1. Create a counter composable.
2. Add a breakpoint inside the composable.
3. Change the counter value.
4. Observe recomposition.
5. Inspect the state value.
6. Modify the state update logic.
7. Verify the rendered UI.

### 🖆 Exercise: Release Crash Investigation

1. Build a release-equivalent application.
2. Reproduce a controlled failure.
3. Capture the crash information.
4. Inspect the stack trace.
5. Locate the matching R8 mapping file if the stack is obfuscated.
6. Deobfuscate the stack trace.
7. Identify the original source location.

# 🗁 Key Takeaways

* Android debugging helps identify and correct application defects.
* Android Studio provides an integrated debugger.
* Breakpoints pause execution at selected source locations.
* Conditional breakpoints target specific execution conditions.
* Step Over, Step Into, and Step Out provide execution control.
* Variable inspection reveals application state.
* Watches and expression evaluation help investigate calculations.
* Call stacks explain method execution paths.
* Thread inspection helps diagnose concurrency problems.
* Coroutine debugging requires understanding suspension and dispatchers.
* Compose debugging involves state, layout, and recomposition.
* Native debugging requires tools such as LLDB.
* Release debugging may require R8 mapping files.
* Effective debugging combines controlled reproduction, Logcat, and the debugger.

# 🗁 Knowledge Check

1. What is application debugging?
2. What is the purpose of Android Studio Debugger?
3. What is a breakpoint?
4. How does a conditional breakpoint work?
5. What is the difference between Step Over and Step Into?
6. When should Step Out be used?
7. What is variable inspection?
8. What is a watch expression?
9. What information does a call stack provide?
10. Why is thread inspection useful?
11. What can cause the Android main thread to become unresponsive?
12. How can lifecycle problems be investigated?
13. What should developers inspect when debugging network failures?
14. How does coroutine debugging differ from ordinary sequential execution?
15. What are common Jetpack Compose debugging concerns?
16. What is LLDB used for?
17. Why might a release stack trace contain obfuscated method names?
18. What is the purpose of an R8 mapping file?
19. Why should problems be reproduced before implementing fixes?
20. Why should debugging combine Logcat and breakpoints?

**You are ready to move on when:** you can set breakpoints, control program execution, inspect variables and call stacks, investigate threads and asynchronous operations, and systematically identify the root cause of Android application defects.
