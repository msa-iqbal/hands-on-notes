# Swift Programming Language

Swift is a general-purpose, compiled programming language developed by Apple. It is designed for application development across Apple platforms and can also be used for server-side development, command-line tools, and other software systems.

Swift emphasizes type safety, performance, readable syntax, and modern programming concepts.

It supports object-oriented, functional, and protocol-oriented programming.

For iOS development, Swift is commonly used with frameworks such as SwiftUI, UIKit, Foundation, and Combine.

# 🗁 Swift Overview

### 🖆 Key Characteristics

| Characteristic | Description |
|---|---|
| Compiled | Swift source code is compiled into executable machine code |
| Type-Safe | Prevents many invalid type operations |
| Type Inference | Infers types from expressions when possible |
| Memory Management | Uses Automatic Reference Counting for class instances |
| Optionals | Represents values that may be absent |
| Protocol-Oriented | Uses protocols to define shared behavior |
| Generic Programming | Supports reusable type-safe implementations |
| Error Handling | Provides structured error handling |
| Concurrency | Supports async/await and structured concurrency |
| Interoperability | Integrates with Objective-C and Apple frameworks |

### 🖆 Swift Development Workflow

```mermaid
flowchart TD
    A["Write Swift Source Code"]
    B["Swift Compiler"]
    C["Type Checking"]
    D["Intermediate Representation"]
    E["Optimization"]
    F["Machine Code Generation"]
    G["Executable Application"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

# 🗁 Installing and Using Swift

Swift is included with Xcode on macOS.

### 🖆 Checking Swift Version

```bash
swift --version
```

### 🖆 Running Swift Code

Create a file named `main.swift`:

```swift
print("Hello, Swift!")
```

Run it:

```bash
swift main.swift
```

### 🖆 Compiling Swift Code

Use the Swift compiler directly:

```bash
swiftc main.swift -o application
```

Run the compiled executable:

```bash
./application
```

### 🖆 Swift REPL

The Swift interpreter supports interactive execution.

```bash
swift
```

Example:

```swift
let language = "Swift"
print("Learning \(language)")
```

# 🗁 Swift Syntax Fundamentals

### 🖆 Statements and Expressions

Swift uses statements to perform operations and expressions to produce values.

```swift
let firstNumber = 10
let secondNumber = 20

let result = firstNumber + secondNumber

print(result)
```

### 🖆 Comments

Single-line comment:

```swift
// This is a single-line comment
```

Multiline comment:

```swift
/*
This is a multiline comment.
It can span multiple lines.
*/
```

Documentation comment:

```swift
/// Calculates the total of two numbers.
///
/// - Parameters:
///   - first: First number.
///   - second: Second number.
/// - Returns: The calculated total.
func add(_ first: Int, _ second: Int) -> Int {
    first + second
}
```

# 🗁 Variables and Constants

Swift provides `var` for mutable variables and `let` for immutable constants.

### 🖆 Variable Declaration

```swift
var username = "developer"

username = "swiftDeveloper"

print(username)
```

### 🖆 Constant Declaration

```swift
let applicationName = "NotesApp"

print(applicationName)
```

A constant cannot be reassigned after initialization.

### 🖆 Choosing Between var and let

| Keyword | Behavior | Typical Usage |
|---|---|---|
| `let` | Immutable binding | Values that should not be reassigned |
| `var` | Mutable binding | Values that must change |

Prefer `let` whenever reassignment is unnecessary.

# 🗁 Data Types

Swift provides built-in types for representing common values.

### 🖆 Basic Types

| Type | Description | Example |
|---|---|---|
| `Int` | Integer numbers | `42` |
| `Double` | Floating-point numbers | `19.95` |
| `Float` | Single-precision floating-point numbers | `3.14` |
| `Bool` | Boolean values | `true` |
| `String` | Text | `"Hello"` |
| `Character` | A single extended grapheme cluster | `"A"` |

### 🖆 Explicit Type Annotation

```swift
let age: Int = 25
let price: Double = 99.99
let isActive: Bool = true
let name: String = "Swift"
```

### 🖆 Type Inference

Swift can infer types from assigned values.

```swift
let age = 25
let price = 99.99
let isActive = true
let name = "Swift"
```

The compiler determines the corresponding types.

### 🖆 Type Conversion

Swift does not automatically perform arbitrary numeric conversions.

```swift
let integerValue = 10
let decimalValue = 5.5

let result = Double(integerValue) + decimalValue

print(result)
```

Convert a floating-point value to an integer:

```swift
let price = 19.95

let roundedDown = Int(price)

print(roundedDown)
```

Converting a floating-point value to an integer truncates its fractional part.

# 🗁 Operators

Swift provides operators for arithmetic, comparison, assignment, logical operations, and more.

### 🖆 Arithmetic Operators

| Operator | Operation |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |

```swift
let a = 20
let b = 6

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a % b)
```

### 🖆 Comparison Operators

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

```swift
let age = 25

print(age >= 18)
print(age == 25)
```

### 🖆 Logical Operators

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `\|\|` | Logical OR |
| `!` | Logical NOT |

```swift
let isLoggedIn = true
let hasPermission = true

if isLoggedIn && hasPermission {
    print("Access granted")
}
```

### 🖆 Nil-Coalescing Operator

The nil-coalescing operator provides a fallback value when an optional is `nil`.

```swift
let username: String? = nil

let displayName = username ?? "Guest"

print(displayName)
```

# 🗁 Strings

Swift's `String` type represents Unicode text.

### 🖆 Creating Strings

```swift
let firstName = "Muhammad"
let lastName = "Iqbal"

let fullName = firstName + " " + lastName

print(fullName)
```

### 🖆 String Interpolation

```swift
let username = "developer"
let score = 95

let message = "User \(username) scored \(score)"

print(message)
```

### 🖆 Multiline Strings

```swift
let description = """
Swift is a modern programming language.
It is widely used for Apple platform development.
"""

print(description)
```

### 🖆 String Operations

```swift
let text = "Hello Swift"

print(text.count)
print(text.isEmpty)
print(text.uppercased())
print(text.lowercased())
print(text.contains("Swift"))
```

### 🖆 String Mutation

```swift
var message = "Hello"

message.append(" Swift")

print(message)
```

Strings declared with `let` cannot be mutated.

# 🗁 Collections

Swift provides three primary collection types:

* Array
* Dictionary
* Set

### 🖆 Arrays

An array stores an ordered collection of values of the same element type.

```swift
var numbers = [10, 20, 30, 40]

print(numbers[0])

numbers.append(50)

numbers.remove(at: 1)

print(numbers)
```

Declare an explicitly typed array:

```swift
let names: [String] = [
    "Ali",
    "Sara",
    "John"
]
```

### 🖆 Array Operations

```swift
var numbers = [5, 10, 15]

numbers.append(20)
numbers.insert(2, at: 0)

let first = numbers.first
let last = numbers.last

print(numbers.count)
print(first as Any)
print(last as Any)
```

### 🖆 Dictionaries

A dictionary stores key-value pairs.

```swift
var user = [
    "name": "Ali",
    "country": "Bangladesh"
]

print(user["name"] ?? "Unknown")

user["role"] = "Developer"

print(user)
```

Declare a typed dictionary:

```swift
let scores: [String: Int] = [
    "Ali": 90,
    "Sara": 95,
    "John": 85
]
```

### 🖆 Sets

A set stores unique values without maintaining a guaranteed order.

```swift
var languages: Set<String> = [
    "Swift",
    "Kotlin",
    "Java"
]

languages.insert("Swift")
languages.insert("Python")

print(languages)
```

### 🖆 Set Operations

```swift
let firstSet: Set<Int> = [1, 2, 3, 4]
let secondSet: Set<Int> = [3, 4, 5, 6]

print(firstSet.union(secondSet))
print(firstSet.intersection(secondSet))
print(firstSet.subtracting(secondSet))
```

# 🗁 Control Flow

Control flow statements determine which instructions execute and how often they execute.

### 🖆 if and else

```swift
let temperature = 30

if temperature > 35 {
    print("Very hot")
} else if temperature > 25 {
    print("Warm")
} else {
    print("Cool")
}
```

### 🖆 switch

Swift's `switch` statement supports multiple matching patterns.

```swift
let statusCode = 404

switch statusCode {
case 200:
    print("Success")
case 401:
    print("Unauthorized")
case 404:
    print("Not found")
case 500...599:
    print("Server error")
default:
    print("Unknown status")
}
```

Unlike some languages, Swift does not implicitly fall through to the next case.

### 🖆 for-in Loop

```swift
let names = ["Ali", "Sara", "John"]

for name in names {
    print(name)
}
```

### 🖆 Range-Based Loop

```swift
for number in 1...5 {
    print(number)
}
```

Use `..<` for a half-open range:

```swift
for number in 0..<5 {
    print(number)
}
```

### 🖆 while Loop

```swift
var counter = 1

while counter <= 5 {
    print(counter)
    counter += 1
}
```

### 🖆 repeat-while Loop

```swift
var counter = 1

repeat {
    print(counter)
    counter += 1
} while counter <= 5
```

A `repeat-while` loop executes its body at least once.

### 🖆 break and continue

```swift
for number in 1...10 {
    if number == 3 {
        continue
    }

    if number == 8 {
        break
    }

    print(number)
}
```

# 🗁 Functions

Functions organize reusable operations into named units.

### 🖆 Function Declaration

```swift
func greet() {
    print("Hello, Swift!")
}

greet()
```

### 🖆 Parameters and Return Values

```swift
func add(first: Int, second: Int) -> Int {
    return first + second
}

let result = add(first: 10, second: 20)

print(result)
```

### 🖆 External and Internal Parameter Names

Swift supports separate external and internal parameter names.

```swift
func greetUser(name username: String) {
    print("Hello, \(username)")
}

greetUser(name: "Ali")
```

Use `_` to omit the external parameter label:

```swift
func square(_ number: Int) -> Int {
    number * number
}

print(square(5))
```

### 🖆 Default Parameters

```swift
func greet(
    name: String,
    message: String = "Welcome"
) {
    print("\(message), \(name)")
}

greet(name: "Ali")
greet(name: "Sara", message: "Good morning")
```

### 🖆 Multiple Return Values

Functions can return tuples.

```swift
func calculate(
    _ first: Int,
    _ second: Int
) -> (sum: Int, difference: Int) {

    return (
        sum: first + second,
        difference: first - second
    )
}

let result = calculate(20, 5)

print(result.sum)
print(result.difference)
```

### 🖆 Closures

Closures are self-contained blocks of functionality that can be passed around and executed.

```swift
let greeting = {
    print("Hello from a closure")
}

greeting()
```

A closure with parameters and a return type:

```swift
let multiply: (Int, Int) -> Int = { first, second in
    first * second
}

print(multiply(5, 4))
```

### 🖆 Trailing Closure Syntax

```swift
let numbers = [1, 2, 3, 4, 5]

let doubled = numbers.map { number in
    number * 2
}

print(doubled)
```

# 🗁 Optionals

Optionals represent values that may or may not exist.

An optional can contain a value or `nil`.

### 🖆 Optional Declaration

```swift
var username: String? = "Ali"

username = nil
```

### 🖆 Optional Binding

Optional binding safely extracts an optional value.

```swift
let username: String? = "Ali"

if let username {
    print("Welcome, \(username)")
} else {
    print("Username unavailable")
}
```

### 🖆 Guard Statement

`guard` is useful for validating conditions and exiting a scope early.

```swift
func printUsername(_ username: String?) {
    guard let username else {
        print("Username is missing")
        return
    }

    print(username)
}
```

### 🖆 Forced Unwrapping

```swift
let username: String? = "Ali"

print(username!)
```

Forced unwrapping assumes the optional contains a value. It causes a runtime failure when the value is `nil`.

Prefer optional binding or another safe unwrapping technique.

### 🖆 Optional Chaining

Optional chaining accesses properties and methods through an optional value.

```swift
struct User {
    let name: String
}

let user: User? = User(name: "Ali")

let username = user?.name

print(username as Any)
```

### 🖆 Optional Map and FlatMap

`map` transforms a wrapped value when present.

```swift
let number: Int? = 10

let doubled = number.map { $0 * 2 }

print(doubled as Any)
```

`flatMap` is useful when the transformation itself returns an optional.

```swift
let text: String? = "42"

let number = text.flatMap(Int.init)

print(number as Any)
```

# 🗁 Enumerations

Enumerations define a group of related values.

### 🖆 Basic Enumeration

```swift
enum Direction {
    case north
    case south
    case east
    case west
}

let direction = Direction.north
```

### 🖆 Raw Values

```swift
enum HTTPStatus: Int {
    case success = 200
    case unauthorized = 401
    case notFound = 404
    case serverError = 500
}

let status = HTTPStatus.notFound

print(status.rawValue)
```

### 🖆 Associated Values

```swift
enum NetworkResult {
    case success(String)
    case failure(Int)
}

let result = NetworkResult.success("Data loaded")

switch result {
case .success(let message):
    print(message)

case .failure(let code):
    print("Error:", code)
}
```

### 🖆 Computed Properties in Enums

```swift
enum ApplicationState {
    case loading
    case ready
    case failed

    var description: String {
        switch self {
        case .loading:
            return "Loading"
        case .ready:
            return "Ready"
        case .failed:
            return "Failed"
        }
    }
}
```

# 🗁 Structures and Classes

Swift supports structures and classes for modeling data and behavior.

### 🖆 Structures

Structures are value types.

```swift
struct User {
    var name: String
    var age: Int

    func introduce() {
        print("I am \(name)")
    }
}

var user = User(name: "Ali", age: 25)

user.introduce()
```

Structures receive a memberwise initializer by default when no custom initializer changes the synthesized initializer behavior.

### 🖆 Structure Value Semantics

Assigning a structure creates an independent value.

```swift
struct Point {
    var x: Int
    var y: Int
}

var firstPoint = Point(x: 10, y: 20)
var secondPoint = firstPoint

secondPoint.x = 50

print(firstPoint.x)
print(secondPoint.x)
```

### 🖆 Classes

Classes are reference types.

```swift
class User {
    var name: String

    init(name: String) {
        self.name = name
    }

    func introduce() {
        print("I am \(name)")
    }
}

let user = User(name: "Ali")

user.introduce()
```

### 🖆 Class Reference Semantics

```swift
class Counter {
    var value = 0
}

let first = Counter()
let second = first

second.value = 10

print(first.value)
```

Both references point to the same class instance.

### 🖆 Structure Versus Class

| Feature | Structure | Class |
|---|---|---|
| Type Category | Value type | Reference type |
| Inheritance | No class inheritance | Supports inheritance |
| Copy Behavior | Value semantics | Reference semantics |
| Deinitializers | Not supported | Supported |
| Identity | No object identity | Has reference identity |
| Typical Usage | Data models and values | Shared mutable state and reference-based objects |

Swift generally encourages value types when reference semantics are unnecessary.

# 🗁 Initializers and Deinitializers

Initializers establish valid initial state for instances.

### 🖆 Structure Initializer

```swift
struct Product {
    let name: String
    let price: Double

    init(name: String, price: Double) {
        self.name = name
        self.price = price
    }
}

let product = Product(
    name: "Keyboard",
    price: 49.99
)
```

### 🖆 Class Initializer

```swift
class Account {
    let username: String

    init(username: String) {
        self.username = username
    }
}

let account = Account(username: "developer")
```

### 🖆 Convenience Initializer

```swift
class User {
    let name: String
    let role: String

    init(name: String, role: String) {
        self.name = name
        self.role = role
    }

    convenience init(name: String) {
        self.init(name: name, role: "Member")
    }
}

let user = User(name: "Ali")
```

### 🖆 Deinitializer

A deinitializer executes when a class instance is deallocated.

```swift
class Resource {
    init() {
        print("Resource created")
    }

    deinit {
        print("Resource released")
    }
}
```

# 🗁 Properties

Properties associate values with types.

### 🖆 Stored Properties

```swift
struct User {
    var name: String
    let identifier: Int
}
```

### 🖆 Computed Properties

```swift
struct Rectangle {
    var width: Double
    var height: Double

    var area: Double {
        width * height
    }
}

let rectangle = Rectangle(
    width: 10,
    height: 5
)

print(rectangle.area)
```

### 🖆 Property Observers

Property observers respond to changes in stored properties.

```swift
class Temperature {
    var celsius: Double = 0 {
        willSet {
            print("New value:", newValue)
        }

        didSet {
            print("Previous value:", oldValue)
        }
    }
}

let temperature = Temperature()

temperature.celsius = 25
```

### 🖆 Lazy Properties

A lazy stored property is initialized only when it is first accessed.

```swift
class DataManager {
    lazy var records: [String] = {
        print("Loading records")
        return ["A", "B", "C"]
    }()
}

let manager = DataManager()

print(manager.records)
```

# 🗁 Methods

Methods are functions associated with a type.

### 🖆 Instance Methods

```swift
struct Calculator {
    func add(_ first: Int, _ second: Int) -> Int {
        first + second
    }
}

let calculator = Calculator()

print(calculator.add(10, 20))
```

### 🖆 Mutating Methods

Structures and enumerations use `mutating` methods to modify their own stored properties.

```swift
struct Counter {
    var value = 0

    mutating func increment() {
        value += 1
    }
}

var counter = Counter()

counter.increment()

print(counter.value)
```

### 🖆 Type Methods

Type methods are called on the type itself.

```swift
struct MathUtility {
    static func square(_ number: Int) -> Int {
        number * number
    }
}

print(MathUtility.square(5))
```

# 🗁 Access Control

Access control restricts access to declarations and implementation details.

### 🖆 Access Levels

| Access Level | Visibility |
|---|---|
| `open` | Accessible and subclassable outside the defining module, where applicable |
| `public` | Accessible outside the defining module |
| `package` | Accessible within the same package |
| `internal` | Accessible throughout the defining module |
| `fileprivate` | Accessible within the same source file |
| `private` | Accessible within the enclosing declaration and its extensions in the same file |

`internal` is the default access level for most declarations.

### 🖆 Access Control Example

```swift
public struct User {
    public let name: String

    private var password: String

    public init(name: String, password: String) {
        self.name = name
        self.password = password
    }
}
```

Access control helps define public APIs while protecting internal implementation details.

# 🗁 Protocols

Protocols define requirements that conforming types must implement.

They are central to Swift's protocol-oriented programming model.

### 🖆 Protocol Declaration

```swift
protocol Drivable {
    func start()
    func stop()
}
```

### 🖆 Protocol Conformance

```swift
struct Car: Drivable {
    func start() {
        print("Car started")
    }

    func stop() {
        print("Car stopped")
    }
}

let car = Car()

car.start()
car.stop()
```

### 🖆 Protocol Properties

```swift
protocol IdentifiableItem {
    var identifier: String { get }
}

struct Product: IdentifiableItem {
    let identifier: String
}
```

### 🖆 Protocol Extensions

Extensions can provide default implementations.

```swift
protocol Greeter {
    func greet()
}

extension Greeter {
    func greet() {
        print("Hello!")
    }
}

struct User: Greeter {}

let user = User()

user.greet()
```

### 🖆 Protocol-Oriented Design

```mermaid
flowchart TD
    A["Protocol"]
    B["Type A"]
    C["Type B"]
    D["Type C"]
    E["Shared Consumer"]

    A --> B
    A --> C
    A --> D
    B --> E
    C --> E
    D --> E
```

Protocols allow different types to provide compatible behavior without requiring a shared class inheritance hierarchy.

# 🗁 Extensions

Extensions add functionality to existing types without modifying their original declarations.

### 🖆 Extending a Type

```swift
extension String {
    var isLong: Bool {
        count > 10
    }
}

let message = "Learning Swift programming"

print(message.isLong)
```

### 🖆 Adding Methods

```swift
extension Int {
    func squared() -> Int {
        self * self
    }
}

print(5.squared())
```

### 🖆 Protocol Conformance Through Extensions

```swift
struct User {
    let name: String
}

extension User: CustomStringConvertible {
    var description: String {
        "User: \(name)"
    }
}

let user = User(name: "Ali")

print(user)
```

Extensions cannot add stored properties to existing types.

# 🗁 Generics

Generics allow developers to write reusable implementations that work with different types while preserving type safety.

### 🖆 Generic Function

```swift
func swapValues<T>(
    _ first: inout T,
    _ second: inout T
) {
    let temporary = first
    first = second
    second = temporary
}

var a = 10
var b = 20

swapValues(&a, &b)

print(a, b)
```

### 🖆 Generic Type

```swift
struct Container<T> {
    var value: T
}

let numberContainer = Container(value: 100)
let textContainer = Container(value: "Swift")
```

### 🖆 Generic Constraints

```swift
func findMaximum<T: Comparable>(
    _ first: T,
    _ second: T
) -> T {
    first > second ? first : second
}

print(findMaximum(10, 20))
```

### 🖆 Associated Types

Protocols can define associated types.

```swift
protocol Repository {
    associatedtype Item

    func save(_ item: Item)
    func fetch() -> [Item]
}
```

Associated types allow conforming types to determine the concrete type used by the protocol.

# 🗁 Error Handling

Swift provides structured error handling through `Error`, `throw`, `throws`, `try`, and `do-catch`.

### 🖆 Defining an Error

```swift
enum AuthenticationError: Error {
    case invalidCredentials
    case accountLocked
}
```

### 🖆 Throwing Functions

```swift
func login(
    username: String,
    password: String
) throws {

    guard username == "admin" && password == "secret" else {
        throw AuthenticationError.invalidCredentials
    }

    print("Login successful")
}
```

### 🖆 Handling Errors

```swift
do {
    try login(
        username: "admin",
        password: "secret"
    )
} catch AuthenticationError.invalidCredentials {
    print("Invalid credentials")
} catch {
    print("Unexpected error:", error)
}
```

### 🖆 try?, try

`try?` converts a throwing expression into an optional result.

```swift
let number = try? Int("123")

print(number as Any)
```

`try!` disables normal error propagation and causes a runtime failure if the operation throws.

```swift
let number = try! Int("123")

print(number)
```

Use `try!` only when failure is guaranteed to be impossible by a strong invariant.

# 🗁 Memory Management

Swift uses Automatic Reference Counting (ARC) to manage the lifetime of class instances.

ARC tracks strong references to class instances and deallocates an instance when its strong reference count reaches zero.

### 🖆 Strong References

A strong reference keeps an instance alive.

```swift
class User {
    let name: String

    init(name: String) {
        self.name = name
    }
}

var firstUser: User? = User(name: "Ali")

var secondUser = firstUser

firstUser = nil

print(secondUser?.name as Any)
```

The instance remains alive because `secondUser` still holds a strong reference.

### 🖆 Weak References

A weak reference does not keep an instance alive.

```swift
class User {
    let name: String

    init(name: String) {
        self.name = name
    }
}

class UserObserver {
    weak var user: User?
}
```

Weak references must refer to optional class references because they become `nil` when the referenced instance is deallocated.

### 🖆 Unowned References

An unowned reference does not keep an instance alive and is expected to remain valid when accessed.

```swift
class Customer {
    let name: String

    init(name: String) {
        self.name = name
    }
}

class CreditCard {
    let number: String
    unowned let customer: Customer

    init(number: String, customer: Customer) {
        self.number = number
        self.customer = customer
    }
}
```

Accessing an unowned reference after its referenced object has been deallocated causes a runtime failure.

### 🖆 Retain Cycles

A retain cycle occurs when objects strongly reference one another, preventing ARC from releasing them.

```mermaid
flowchart TD
    A["Object A"]
    B["Object B"]

    A -->|"Strong Reference"| B
    B -->|"Strong Reference"| A
```

Use `weak` or `unowned` references where the ownership relationship requires them.

### 🖆 Capture Lists

Closures can capture references to class instances.

A capture list can prevent a strong reference cycle.

```swift
class ViewModel {
    var onUpdate: (() -> Void)?

    func configure() {
        onUpdate = { [weak self] in
            guard let self else {
                return
            }

            print("Updated:", self)
        }
    }
}
```

# 🗁 Concurrency

Swift provides modern concurrency features for writing asynchronous and parallel code.

Important concepts include:

* `async`
* `await`
* `Task`
* `async let`
* Task groups
* Actors
* MainActor
* Sendable
* Structured concurrency

### 🖆 Asynchronous Functions

An asynchronous function can suspend while waiting for an operation to complete.

```swift
func fetchData() async -> String {
    return "Data loaded"
}

Task {
    let result = await fetchData()

    print(result)
}
```

### 🖆 Calling Asynchronous APIs

```swift
import Foundation

func fetchUsers() async throws -> Data {
    let url = URL(
        string: "https://example.com/users"
    )!

    let (data, _) = try await URLSession.shared.data(from: url)

    return data
}
```

### 🖆 Task

A task provides a unit of asynchronous work.

```swift
Task {
    print("Task started")

    await Task.yield()

    print("Task completed")
}
```

### 🖆 async let

`async let` starts child asynchronous operations that can be awaited later.

```swift
func fetchProfile() async -> String {
    "Profile"
}

func fetchSettings() async -> String {
    "Settings"
}

func loadApplication() async {
    async let profile = fetchProfile()
    async let settings = fetchSettings()

    let result = await (profile, settings)

    print(result.0)
    print(result.1)
}
```

### 🖆 Actors

Actors protect mutable state from concurrent access.

```swift
actor Counter {
    private var value = 0

    func increment() {
        value += 1
    }

    func getValue() -> Int {
        value
    }
}

let counter = Counter()

Task {
    await counter.increment()

    let value = await counter.getValue()

    print(value)
}
```

### 🖆 MainActor

`MainActor` provides an isolation context commonly used for UI-related state.

```swift
@MainActor
final class UserViewModel {
    private(set) var username = ""

    func updateUsername(_ value: String) {
        username = value
    }
}
```

# 🗁 Swift Access to Apple Frameworks

Swift integrates with Apple's platform frameworks.

### 🖆 Foundation

Foundation provides common application services.

```swift
import Foundation

let currentDate = Date()
let formatter = DateFormatter()

formatter.dateStyle = .long

print(formatter.string(from: currentDate))
```

### 🖆 SwiftUI

SwiftUI provides a declarative interface framework.

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Hello, iOS")

            Button("Tap Me") {
                print("Button tapped")
            }
        }
        .padding()
    }
}
```

### 🖆 UIKit

UIKit provides imperative APIs for application interfaces and system interaction.

```swift
import UIKit

let label = UILabel()

label.text = "Hello, UIKit"
label.textAlignment = .center
```

# 🗁 Swift Testing and Debugging

Swift applications can be tested using XCTest and Apple's newer Swift Testing framework.

### 🖆 XCTest Example

```swift
import XCTest
@testable import NotesApp

final class CalculatorTests: XCTestCase {

    func testAddition() {
        let result = 10 + 20

        XCTAssertEqual(result, 30)
    }
}
```

### 🖆 Swift Testing Example

```swift
import Testing

@Test
func additionWorks() {
    let result = 10 + 20

    #expect(result == 30)
}
```

### 🖆 Debugging with LLDB

Xcode integrates LLDB as its debugger.

Common commands:

| Command | Purpose |
|---|---|
| `po expression` | Prints an object's description |
| `p expression` | Evaluates an expression |
| `bt` | Displays the backtrace |
| `frame variable` | Displays current frame variables |
| `continue` | Resumes execution |
| `next` | Executes the next source line |
| `step` | Steps into a function |
| `finish` | Continues until the current function returns |

# 🗁 Swift Package Organization

Swift projects can be organized into modules and packages.

### 🖆 Example Application Structure

```text
NotesApp/
├── App/
│   └── NotesApp.swift
├── Models/
│   └── Note.swift
├── Views/
│   ├── NoteListView.swift
│   └── NoteDetailView.swift
├── ViewModels/
│   └── NoteViewModel.swift
├── Services/
│   └── NoteService.swift
├── Utilities/
│   └── DateFormatterUtility.swift
└── Resources/
```

This structure separates responsibilities and improves maintainability.

### 🖆 Swift Package Structure

```text
Utilities/
├── Package.swift
├── Sources/
│   └── Utilities/
│       └── StringExtensions.swift
└── Tests/
    └── UtilitiesTests/
        └── UtilitiesTests.swift
```

# 🗁 Common Swift Errors

| Error | Possible Cause | Resolution |
|---|---|---|
| Cannot assign to let constant | Attempting to modify an immutable binding | Use `var` when mutation is required |
| Value of optional type must be unwrapped | Optional value accessed without unwrapping | Use optional binding or chaining |
| Cannot convert value of type | Incompatible types | Apply an appropriate conversion |
| Missing return | Function does not produce its declared result | Return a valid value |
| Use of unresolved identifier | Missing declaration or incorrect name | Verify scope and spelling |
| Ambiguous use | Multiple matching declarations | Add explicit type information |
| Circular reference | Strong reference cycle | Review ownership and capture lists |
| Data race | Concurrent unsynchronized access | Use actors or appropriate isolation |

# 🗁 Swift Best Practices

### 🖆 Language Design

* Prefer constants over mutable variables.
* Use meaningful type and variable names.
* Keep functions focused on one responsibility.
* Use value types when reference semantics are unnecessary.
* Use protocols to define reusable behavior.
* Use generics for type-safe reusable abstractions.
* Avoid unnecessary force unwrapping.

### 🖆 Memory Management

* Understand ARC ownership.
* Avoid strong reference cycles.
* Use weak references where appropriate.
* Use unowned references only when lifetime guarantees are valid.
* Avoid unnecessary retained objects.

### 🖆 Concurrency

* Prefer structured concurrency for related asynchronous work.
* Use actors to protect shared mutable state.
* Keep UI-related mutations isolated to the main actor.
* Handle task cancellation.
* Use Sendable and isolation rules to reason about data transfer.

### 🖆 Application Development

* Separate business logic from interface code.
* Use Foundation and platform frameworks appropriately.
* Write unit tests for important logic.
* Handle errors explicitly.
* Keep dependencies manageable.
* Follow Apple's platform conventions.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Calculator

Create a Swift calculator supporting:

* Addition.
* Subtraction.
* Multiplication.
* Division.
* Remainder.
* Input validation.

### 🖆 Exercise: Build a User Model

Create a `User` structure containing:

* Identifier.
* Name.
* Email.
* Account status.

Add computed properties and methods.

### 🖆 Exercise: Implement a Repository Protocol

Create a generic repository protocol with operations for saving, retrieving, updating, and deleting records.

Implement it using an in-memory data structure.

### 🖆 Exercise: Practice Optionals

Build a function that accepts optional user information.

Handle missing values using:

* Optional binding.
* Guard statements.
* Optional chaining.
* Nil-coalescing.

### 🖆 Exercise: Practice ARC

Create two classes that reference one another.

Observe how strong references can create a retain cycle and resolve it using a weak reference.

### 🖆 Exercise: Implement Concurrency

Create asynchronous functions that simulate independent data requests.

Use `async let` to execute them concurrently and combine their results.

# 🗁 Summary

Swift is a modern, type-safe programming language used extensively for Apple-platform development.

Important concepts include:

* Variables, constants, and data types.
* Operators and control flow.
* Collections and functions.
* Optionals and error handling.
* Structures, classes, and enumerations.
* Properties, methods, and extensions.
* Protocols and generics.
* Access control.
* Automatic Reference Counting.
* Asynchronous programming and concurrency.
* Foundation, SwiftUI, and UIKit integration.
* Testing, debugging, and package organization.

A strong understanding of Swift provides the foundation for building maintainable and reliable iOS applications.

# 🗁 Further Learning

* Swift Documentation: <https://www.swift.org/documentation/>
* The Swift Programming Language: <https://docs.swift.org/swift-book/documentation/the-swift-programming-language/>
* Swift API Design Guidelines: <https://www.swift.org/documentation/api-design-guidelines/>
* Swift Package Manager: <https://www.swift.org/documentation/package-manager/>
* Swift Concurrency: <https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/>
* Swift Evolution: <https://www.swift.org/swift-evolution/>
* Apple Developer Documentation: <https://developer.apple.com/documentation/>
