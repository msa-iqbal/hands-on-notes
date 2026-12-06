# PowerShell Arrays and Hashtables

Arrays and hashtables are fundamental PowerShell data structures used to store, organize, access, and manipulate collections of data.

* **Arrays** store multiple values in an ordered collection. Each element is accessed through a numeric index.
* **Hashtables** store data as key-value pairs. Each value is accessed through its associated key.

They are widely used in automation scripts, system administration, configuration management, data processing, and reporting.

# 🗁 Arrays

An array stores multiple values in a single variable.

**Create an array:**

```powershell
$numbers = 10, 20, 30, 40, 50

$users = @(
    "Alice"
    "Bob"
    "Charlie"
)
```

The `@()` array subexpression operator explicitly creates an array, including when the result contains zero or one elements.

**Display an array:**

```powershell
$users
```

**Display array elements:**

```powershell
Write-Output $users
```

**Check the variable type:**

```powershell
$users.GetType().FullName
```

For an ordinary PowerShell array, the result is:

```text
System.Object[]
```

# 🗁 Array Indexing

PowerShell arrays use zero-based indexing.

| Index | Element |
|---:|---|
| 0 | Alice |
| 1 | Bob |
| 2 | Charlie |

**Access an element:**

```powershell
$users = @(
    "Alice"
    "Bob"
    "Charlie"
)

$users[0]
$users[1]
$users[2]
```

**Access the last element:**

```powershell
$users[-1]
```

**Access the second-last element:**

```powershell
$users[-2]
```

**Access multiple elements:**

```powershell
$users[0, 2]
```

**Access a range of elements:**

```powershell
$users[0..1]
```

**Access elements using a variable:**

```powershell
$index = 1

$users[$index]
```

An index outside the valid range produces an indexing error.

# 🗁 Array Length and Count

Use `.Length` or `.Count` to determine the number of elements.

```powershell
$numbers = @(10, 20, 30, 40, 50)

$numbers.Length
$numbers.Count
```

**Check whether an array is empty:**

```powershell
$items = @()

if ($items.Count -eq 0) {
    Write-Output "Array is empty."
}
```

**Get the first and last indexes:**

```powershell
$numbers = @(10, 20, 30, 40, 50)

$firstIndex = 0
$lastIndex = $numbers.Length - 1

Write-Output "First index: $firstIndex"
Write-Output "Last index: $lastIndex"
```

# 🗁 Adding Elements to Arrays

The `+=` operator appends elements to an array.

```powershell
$users = @("Alice", "Bob")

$users += "Charlie"

$users
```

**Add multiple elements:**

```powershell
$users += @(
    "David"
    "Eve"
)

$users
```

**Create an array conditionally:**

```powershell
$users = @()

if ($true) {
    $users += "Alice"
}

if ($true) {
    $users += "Bob"
}

$users
```

The `+=` operator creates a new array containing the previous elements and the appended values. Repeatedly using it for large collections can be inefficient.

For large collections, consider using `System.Collections.Generic.List[T]`.

# 🗁 Updating Array Elements

Assign a new value to an existing index.

```powershell
$users = @(
    "Alice"
    "Bob"
    "Charlie"
)

$users[1] = "David"

$users
```

**Update multiple elements:**

```powershell
$numbers = @(10, 20, 30, 40)

$numbers[0] = 100
$numbers[2] = 300

$numbers
```

An ordinary PowerShell array has a fixed size after creation. You can replace existing elements, but you cannot directly add or remove individual elements without creating another array.

# 🗁 Removing Array Elements

Use filtering or collection operations to create a new array without unwanted elements.

**Remove a value using Where-Object:**

```powershell
$numbers = @(10, 20, 30, 40, 50)

$numbers = @(
    $numbers | Where-Object { $_ -ne 30 }
)

$numbers
```

**Remove elements by condition:**

```powershell
$numbers = @(10, 15, 20, 25, 30, 35)

$numbers = @(
    $numbers | Where-Object { $_ -gt 20 }
)

$numbers
```

**Remove an element by index:**

```powershell
$users = @("Alice", "Bob", "Charlie")

$indexToRemove = 1

$users = @(
    for ($i = 0; $i -lt $users.Length; $i++) {
        if ($i -ne $indexToRemove) {
            $users[$i]
        }
    }
)

$users
```

These operations create a replacement array rather than modifying the original array in place.

# 🗁 Array Slicing

Array slicing retrieves a subset of elements.

**Retrieve a range:**

```powershell
$numbers = @(10, 20, 30, 40, 50, 60)

$numbers[1..3]
```

**Retrieve the first three elements:**

```powershell
$numbers[0..2]
```

**Retrieve the last three elements:**

```powershell
$numbers[-3..-1]
```

**Retrieve selected indexes:**

```powershell
$numbers[0, 2, 4]
```

**Reverse an array using reversed indexes:**

```powershell
$numbers = @(10, 20, 30, 40)

$numbers[($numbers.Length - 1)..0]
```

For a general-purpose reversal, use:

```powershell
[array]::Reverse($numbers)

$numbers
```

`[array]::Reverse()` modifies the supplied array.

# 🗁 Looping Through Arrays

Use `foreach` to process each element.

```powershell
$users = @(
    "Alice"
    "Bob"
    "Charlie"
)

foreach ($user in $users) {
    Write-Output $user
}
```

**Using a for loop:**

```powershell
$numbers = @(10, 20, 30, 40)

for ($i = 0; $i -lt $numbers.Length; $i++) {
    Write-Output $numbers[$i]
}
```

**Using ForEach-Object:**

```powershell
$users | ForEach-Object {
    Write-Output "User: $_"
}
```

**Using ForEach-Object with transformations:**

```powershell
$numbers = @(1, 2, 3, 4, 5)

$squares = $numbers | ForEach-Object {
    $_ * $_
}

$squares
```

The `$_` automatic variable represents the current pipeline object.

# 🗁 Array Searching and Filtering

Use comparison operators and `Where-Object` to find elements.

**Check whether an array contains a value:**

```powershell
$users = @("Alice", "Bob", "Charlie")

$users -contains "Bob"
```

**Check whether an array does not contain a value:**

```powershell
$users -notcontains "David"
```

**Find matching elements:**

```powershell
$numbers = @(10, 15, 20, 25, 30, 35)

$numbers | Where-Object { $_ -gt 20 }
```

**Find an exact value:**

```powershell
$users | Where-Object { $_ -eq "Alice" }
```

**Case-sensitive matching:**

```powershell
$users = @("Alice", "alice", "ALICE")

$users -ceq "alice"
```

PowerShell comparison operators are generally case-insensitive by default. Prefixing an operator with `c`, such as `-ceq` or `-cmatch`, makes it case-sensitive.

# 🗁 Array Sorting and Uniqueness

Use `Sort-Object` to sort array elements.

**Sort ascending:**

```powershell
$numbers = @(50, 10, 40, 20, 30)

$numbers | Sort-Object
```

**Sort descending:**

```powershell
$numbers | Sort-Object -Descending
```

**Sort strings:**

```powershell
$users = @(
    "Charlie"
    "Alice"
    "Bob"
)

$users | Sort-Object
```

**Remove duplicate values:**

```powershell
$numbers = @(10, 20, 10, 30, 20, 40)

$numbers | Sort-Object -Unique
```

**Get unique values without sorting:**

```powershell
$numbers = @(10, 20, 10, 30, 20, 40)

$uniqueNumbers = [System.Collections.Generic.HashSet[int]]::new()

foreach ($number in $numbers) {
    [void]$uniqueNumbers.Add($number)
}

$uniqueNumbers
```

A hash set maintains uniqueness but does not guarantee the original array order.

# 🗁 Array Operators

PowerShell provides operators for common array operations.

| Operator | Purpose |
|---|---|
| `+` | Combine arrays |
| `+=` | Append elements |
| `-contains` | Check whether a value exists |
| `-notcontains` | Check whether a value does not exist |
| `-in` | Check whether a value exists in a collection |
| `-notin` | Check whether a value does not exist in a collection |
| `..` | Generate a range |
| `,` | Create or wrap an array element |
| `@()` | Create an array |
| `-join` | Join elements into a string |
| `-split` | Split a string into elements |

**Combine arrays:**

```powershell
$array1 = @(10, 20, 30)
$array2 = @(40, 50, 60)

$result = $array1 + $array2

$result
```

**Generate a range:**

```powershell
$numbers = 1..10

$numbers
```

**Join array elements:**

```powershell
$users = @("Alice", "Bob", "Charlie")

$result = $users -join ", "

Write-Output $result
```

**Split a string into an array:**

```powershell
$csv = "Alice,Bob,Charlie"

$users = $csv -split ","

$users
```

**Use the `-in` operator:**

```powershell
"Bob" -in @("Alice", "Bob", "Charlie")
```

# 🗁 Single-Element Arrays and Array Unrolling

PowerShell automatically enumerates collections when writing them to the success output stream.

This behavior can affect how function results and pipeline output are assigned.

**Potential issue:**

```powershell
function Get-SingleUser {
    return @("Alice")
}

$result = Get-SingleUser

$result.GetType().FullName
```

The returned value can be a string rather than an array because PowerShell enumerates the function output.

**Preserve an array explicitly:**

```powershell
function Get-SingleUser {
    return ,@("Alice")
}

$result = Get-SingleUser

$result.GetType().FullName
```

**Use array subexpressions when collecting pipeline output:**

```powershell
$processes = @(
    Get-Process
)

$processes.Count
```

This makes collection handling more predictable when zero, one, or multiple objects may be returned.

# 🗁 Multidimensional Arrays

PowerShell supports multidimensional arrays through .NET array types.

**Create a two-dimensional array:**

```powershell
$matrix = @(
    @(10, 20, 30),
    @(40, 50, 60),
    @(70, 80, 90)
)
```

The expression above creates an array containing three separate arrays. It is a jagged array, not a true rectangular multidimensional array.

**Create a true two-dimensional array:**

```powershell
$matrix = [int[,]]::new(3, 3)

$matrix[0, 0] = 10
$matrix[0, 1] = 20
$matrix[0, 2] = 30

$matrix[1, 0] = 40
$matrix[1, 1] = 50
$matrix[1, 2] = 60

$matrix[2, 0] = 70
$matrix[2, 1] = 80
$matrix[2, 2] = 90
```

**Access an element:**

```powershell
$matrix[1, 2]
```

**Get array dimensions:**

```powershell
$matrix.Rank
$matrix.GetLength(0)
$matrix.GetLength(1)
```

**Loop through a two-dimensional array:**

```powershell
for ($row = 0; $row -lt $matrix.GetLength(0); $row++) {
    for ($column = 0; $column -lt $matrix.GetLength(1); $column++) {
        Write-Output $matrix[$row, $column]
    }
}
```

# 🗁 Generic Lists

A generic list is a resizable collection that is more efficient than repeatedly appending to an ordinary array.

Use `System.Collections.Generic.List[T]`.

**Create a string list:**

```powershell
$users = [System.Collections.Generic.List[string]]::new()

$users.Add("Alice")
$users.Add("Bob")
$users.Add("Charlie")
```

**Display list elements:**

```powershell
$users
```

**Add multiple elements:**

```powershell
$users.AddRange(
    [string[]]@("David", "Eve")
)
```

**Insert an element:**

```powershell
$users.Insert(1, "Frank")
```

**Remove an element:**

```powershell
[void]$users.Remove("Bob")
```

**Remove an element by index:**

```powershell
$users.RemoveAt(0)
```

**Check whether a value exists:**

```powershell
$users.Contains("Alice")
```

**Get the number of elements:**

```powershell
$users.Count
```

**Convert a list to an array:**

```powershell
$userArray = $users.ToArray()
```

Use generic lists when a script needs frequent additions and removals.

# 🗁 Hashtables

A hashtable stores values as key-value pairs.

Each entry contains:

* **Key:** Identifies the stored value.
* **Value:** The data associated with the key.

**Create a hashtable:**

```powershell
$user = @{
    Name = "Alice"
    Age = 30
    Department = "IT"
}
```

**Display a hashtable:**

```powershell
$user
```

**Access a value using a key:**

```powershell
$user["Name"]
$user["Age"]
```

**Access a value using dot notation:**

```powershell
$user.Name
$user.Department
```

**Get the hashtable type:**

```powershell
$user.GetType().FullName
```

The type is:

```text
System.Collections.Hashtable
```

# 🗁 Hashtable Keys and Values

Use `.Keys` and `.Values` to retrieve all keys and values.

**Get all keys:**

```powershell
$user = @{
    Name = "Alice"
    Age = 30
    Department = "IT"
}

$user.Keys
```

**Get all values:**

```powershell
$user.Values
```

**Get key-value pairs:**

```powershell
$user.GetEnumerator()
```

**Loop through key-value pairs:**

```powershell
foreach ($entry in $user.GetEnumerator()) {
    Write-Output "$($entry.Key): $($entry.Value)"
}
```

**Display keys and values in a table:**

```powershell
$user.GetEnumerator() |
    Select-Object Key, Value |
    Format-Table
```

# 🗁 Adding Hashtable Entries

Assign a value to a new key to add an entry.

```powershell
$user = @{
    Name = "Alice"
    Age = 30
}

$user["Department"] = "IT"

$user
```

**Add an entry using dot notation:**

```powershell
$user.Location = "Dhaka"
```

**Add multiple entries:**

```powershell
$user += @{
    Email = "alice@example.com"
    Active = $true
}
```

**Use Add():**

```powershell
$user.Add("Role", "Administrator")
```

The `Add()` method throws an error if the key already exists.

# 🗁 Updating Hashtable Values

Assign a new value to an existing key.

```powershell
$user = @{
    Name = "Alice"
    Age = 30
    Department = "IT"
}

$user["Age"] = 31

$user.Department = "Engineering"
```

**Update multiple values:**

```powershell
$user["Age"] = 32
$user["Department"] = "Operations"
$user["Active"] = $true

$user
```

When a key already exists, assignment replaces its previous value.

# 🗁 Removing Hashtable Entries

Use `.Remove()` to delete an entry.

```powershell
$user = @{
    Name = "Alice"
    Age = 30
    Department = "IT"
}

$user.Remove("Age")

$user
```

**Remove multiple entries:**

```powershell
$user.Remove("Department")
$user.Remove("Name")
```

**Clear all entries:**

```powershell
$user.Clear()
```

**Check whether a key exists:**

```powershell
$user.ContainsKey("Name")
```

**Check whether a value exists:**

```powershell
$user.ContainsValue("Alice")
```

# 🗁 Hashtable Properties and Methods

| Property or Method | Description |
|---|---|
| `.Keys` | Returns all keys |
| `.Values` | Returns all values |
| `.Count` | Returns the number of entries |
| `.Add()` | Adds a key-value pair |
| `.Remove()` | Removes an entry |
| `.Clear()` | Removes all entries |
| `.ContainsKey()` | Checks whether a key exists |
| `.ContainsValue()` | Checks whether a value exists |
| `.GetEnumerator()` | Returns an enumerator |
| `.Clone()` | Creates a shallow copy |

**Example:**

```powershell
$config = @{
    Server = "WEB01"
    Port = 443
    Environment = "Production"
}

Write-Output "Count: $($config.Count)"

$config.ContainsKey("Server")

$config.ContainsValue(443)
```

# 🗁 Ordered Hashtables

A standard hashtable does not guarantee that entries are returned in insertion order.

Use `[ordered]` when the order of entries matters.

```powershell
$config = [ordered]@{
    Server = "WEB01"
    Port = 443
    Environment = "Production"
}
```

**Display entries:**

```powershell
$config
```

**Add an entry:**

```powershell
$config["Location"] = "Dhaka"
```

**Access values:**

```powershell
$config.Server
$config.Port
```

**Check the type:**

```powershell
$config.GetType().FullName
```

The type is:

```text
System.Collections.Specialized.OrderedDictionary
```

An ordered hashtable preserves insertion order, which is useful for configuration output and predictable reporting.

# 🗁 Case Sensitivity in Hashtables

PowerShell hashtables are case-insensitive by default.

```powershell
$user = @{
    Name = "Alice"
}

$user["name"]
$user["NAME"]
```

These keys refer to the same entry.

To create a case-sensitive hashtable, use `New-Object` with an appropriate comparer.

```powershell
$user = New-Object System.Collections.Hashtable (
    [System.StringComparer]::Ordinal
)

$user.Add("Name", "Alice")
$user.Add("name", "Bob")

$user["Name"]
$user["name"]
```

A case-sensitive hashtable treats `Name` and `name` as separate keys.

# 🗁 Nested Hashtables

A hashtable can contain other hashtables.

This is useful for representing hierarchical configuration data.

```powershell
$server = @{
    Name = "WEB01"

    Network = @{
        IPAddress = "192.168.1.10"
        SubnetMask = "255.255.255.0"
        Gateway = "192.168.1.1"
    }

    Application = @{
        Name = "MyApplication"
        Port = 443
        Environment = "Production"
    }
}
```

**Access nested values:**

```powershell
$server.Name

$server.Network.IPAddress

$server.Application.Port
```

**Update nested values:**

```powershell
$server.Network.IPAddress = "192.168.1.20"

$server.Application.Port = 8443
```

**Display nested data:**

```powershell
$server | ConvertTo-Json -Depth 5
```

The `-Depth` parameter controls how deeply nested objects are serialized.

# 🗁 Hashtable with Arrays

A hashtable can contain arrays as values.

```powershell
$department = @{
    Name = "IT"

    Employees = @(
        "Alice"
        "Bob"
        "Charlie"
    )

    Servers = @(
        "WEB01"
        "DB01"
        "FILE01"
    )
}
```

**Access an array inside a hashtable:**

```powershell
$department.Employees

$department.Employees[0]

$department.Servers[1]
```

**Loop through nested arrays:**

```powershell
foreach ($employee in $department.Employees) {
    Write-Output $employee
}
```

**Add an employee:**

```powershell
$department.Employees += "David"
```

The assignment replaces the array stored in the hashtable with a newly created array.

# 🗁 Hashtable Iteration

Use `foreach` to process hashtable entries.

```powershell
$config = @{
    Server = "WEB01"
    Port = 443
    Environment = "Production"
}

foreach ($key in $config.Keys) {
    Write-Output "$key = $($config[$key])"
}
```

**Iterate through key-value pairs:**

```powershell
foreach ($entry in $config.GetEnumerator()) {
    Write-Output "Key: $($entry.Key)"
    Write-Output "Value: $($entry.Value)"
}
```

**Use ForEach-Object:**

```powershell
$config.GetEnumerator() |
    ForEach-Object {
        Write-Output "$($_.Key): $($_.Value)"
    }
```

# 🗁 Hashtable Filtering

Use `Where-Object` to filter hashtable entries.

```powershell
$servers = @{
    WEB01 = "192.168.1.10"
    DB01 = "192.168.1.20"
    FILE01 = "192.168.1.30"
}

$servers.GetEnumerator() |
    Where-Object {
        $_.Key -like "WEB*"
    }
```

**Filter by value:**

```powershell
$servers.GetEnumerator() |
    Where-Object {
        $_.Value -like "192.168.1.1*"
    }
```

**Create a new hashtable from filtered entries:**

```powershell
$filteredServers = @{}

foreach ($entry in $servers.GetEnumerator()) {
    if ($entry.Key -like "WEB*") {
        $filteredServers[$entry.Key] = $entry.Value
    }
}

$filteredServers
```

# 🗁 Converting Hashtables to Objects

Use `[PSCustomObject]` to create objects from hashtable data.

```powershell
$userData = @{
    Name = "Alice"
    Age = 30
    Department = "IT"
}

$user = [PSCustomObject]$userData

$user
```

**Access object properties:**

```powershell
$user.Name
$user.Age
$user.Department
```

**Display as a table:**

```powershell
$user | Format-Table
```

**Convert multiple hashtables into objects:**

```powershell
$users = @(
    @{
        Name = "Alice"
        Department = "IT"
    }

    @{
        Name = "Bob"
        Department = "HR"
    }

    @{
        Name = "Charlie"
        Department = "Finance"
    }
)

$users |
    ForEach-Object {
        [PSCustomObject]$_
    } |
    Format-Table
```

# 🗁 Converting Objects to Hashtables

Use object properties to construct a hashtable.

```powershell
$user = [PSCustomObject]@{
    Name = "Alice"
    Age = 30
    Department = "IT"
}

$userHashtable = @{}

foreach ($property in $user.PSObject.Properties) {
    $userHashtable[$property.Name] = $property.Value
}

$userHashtable
```

This creates a shallow hashtable containing the object's property names and values.

# 🗁 Working with JSON

Hashtables are commonly used to create and process JSON data.

**Convert a hashtable to JSON:**

```powershell
$config = @{
    Server = "WEB01"
    Port = 443
    Environment = "Production"
}

$json = $config | ConvertTo-Json

$json
```

**Convert nested data to JSON:**

```powershell
$config = @{
    Server = "WEB01"

    Network = @{
        IPAddress = "192.168.1.10"
        Port = 443
    }

    Enabled = $true
}

$json = $config | ConvertTo-Json -Depth 5

$json
```

**Convert JSON to a PowerShell object:**

```powershell
$json = @'
{
    "Name": "Alice",
    "Age": 30,
    "Department": "IT"
}
'@

$user = $json | ConvertFrom-Json

$user.Name
$user.Age
```

**Convert JSON to a hashtable:**

In PowerShell 7 and later, use `-AsHashtable`.

```powershell
$user = $json | ConvertFrom-Json -AsHashtable

$user["Name"]
$user["Age"]
```

In Windows PowerShell 5.1, `ConvertFrom-Json` does not support `-AsHashtable`. Convert the resulting object manually when a hashtable is required.

# 🗁 Working with CSV Data

Hashtables and arrays are useful when processing CSV records.

**Create sample data:**

```powershell
$employees = @(
    [PSCustomObject]@{
        Name = "Alice"
        Department = "IT"
        Salary = 50000
    }

    [PSCustomObject]@{
        Name = "Bob"
        Department = "HR"
        Salary = 45000
    }

    [PSCustomObject]@{
        Name = "Charlie"
        Department = "Finance"
        Salary = 55000
    }
)
```

**Export to CSV:**

```powershell
$employees |
    Export-Csv `
        -Path ".\employees.csv" `
        -NoTypeInformation
```

**Import CSV:**

```powershell
$employees = Import-Csv ".\employees.csv"
```

**Access CSV properties:**

```powershell
foreach ($employee in $employees) {
    Write-Output "$($employee.Name) - $($employee.Department)"
}
```

**Convert a CSV row to a hashtable:**

```powershell
$employee = $employees[0]

$employeeHashtable = @{}

foreach ($property in $employee.PSObject.Properties) {
    $employeeHashtable[$property.Name] = $property.Value
}

$employeeHashtable
```

# 🗁 Practical Example: Server Inventory

Use an array of hashtables to store server information.

```powershell
$servers = @(
    @{
        Name = "WEB01"
        IPAddress = "192.168.1.10"
        Role = "Web"
        Status = "Online"
    }

    @{
        Name = "DB01"
        IPAddress = "192.168.1.20"
        Role = "Database"
        Status = "Online"
    }

    @{
        Name = "FILE01"
        IPAddress = "192.168.1.30"
        Role = "File Server"
        Status = "Offline"
    }
)
```

**Display all servers:**

```powershell
foreach ($server in $servers) {
    Write-Output "$($server.Name) - $($server.IPAddress)"
}
```

**Find online servers:**

```powershell
$servers |
    Where-Object {
        $_.Status -eq "Online"
    }
```

**Find database servers:**

```powershell
$servers |
    Where-Object {
        $_.Role -eq "Database"
    }
```

**Convert to structured objects:**

```powershell
$serverObjects = @(
    foreach ($server in $servers) {
        [PSCustomObject]$server
    }
)

$serverObjects | Format-Table
```

# 🗁 Practical Example: Application Configuration

Use a nested hashtable to maintain application settings.

```powershell
$config = @{
    Application = @{
        Name = "InventorySystem"
        Version = "1.0.0"
        Environment = "Production"
    }

    Database = @{
        Server = "DB01"
        Name = "InventoryDB"
        Port = 1433
    }

    Logging = @{
        Enabled = $true
        Path = "C:\Logs\Inventory"
        Level = "Information"
    }
}
```

**Read configuration values:**

```powershell
$config.Application.Name

$config.Database.Server

$config.Logging.Path
```

**Update configuration:**

```powershell
$config.Application.Version = "1.1.0"

$config.Logging.Level = "Debug"
```

**Save configuration as JSON:**

```powershell
$config |
    ConvertTo-Json -Depth 5 |
    Set-Content -Path ".\appsettings.json"
```

**Load configuration from JSON:**

```powershell
$config = Get-Content ".\appsettings.json" -Raw |
    ConvertFrom-Json -AsHashtable
```

The loading example uses `-AsHashtable`, which requires PowerShell 7 or later.

Avoid storing plaintext passwords or other sensitive credentials in configuration files.

# 🗁 Practical Example: Grouping Data with Hashtables

Use a hashtable to group employees by department.

```powershell
$employees = @(
    [PSCustomObject]@{
        Name = "Alice"
        Department = "IT"
    }

    [PSCustomObject]@{
        Name = "Bob"
        Department = "HR"
    }

    [PSCustomObject]@{
        Name = "Charlie"
        Department = "IT"
    }

    [PSCustomObject]@{
        Name = "David"
        Department = "Finance"
    }
)
```

**Group employees:**

```powershell
$groupedEmployees = @{}

foreach ($employee in $employees) {
    $department = $employee.Department

    if (-not $groupedEmployees.ContainsKey($department)) {
        $groupedEmployees[$department] = @()
    }

    $groupedEmployees[$department] += $employee.Name
}
```

**Display grouped results:**

```powershell
foreach ($department in $groupedEmployees.Keys) {
    Write-Output "Department: $department"

    $groupedEmployees[$department]
}
```

PowerShell also provides `Group-Object` for grouping pipeline objects:

```powershell
$employees |
    Group-Object -Property Department
```

# 🗁 Practical Example: Counting Items with a Hashtable

A hashtable can be used as a frequency counter.

```powershell
$items = @(
    "Apple"
    "Banana"
    "Apple"
    "Orange"
    "Banana"
    "Apple"
)

$counts = @{}

foreach ($item in $items) {
    if ($counts.ContainsKey($item)) {
        $counts[$item]++
    }
    else {
        $counts[$item] = 1
    }
}

$counts
```

**Display sorted counts:**

```powershell
$counts.GetEnumerator() |
    Sort-Object Value -Descending |
    Format-Table Key, Value
```

# 🗁 Practical Example: Comparing Arrays

Compare two arrays to identify common and different values.

```powershell
$groupA = @(
    "Alice"
    "Bob"
    "Charlie"
)

$groupB = @(
    "Bob"
    "Charlie"
    "David"
)
```

**Find common values:**

```powershell
$common = @(
    $groupA |
        Where-Object {
            $_ -in $groupB
        }
)

$common
```

**Find values only in the first array:**

```powershell
$onlyInA = @(
    $groupA |
        Where-Object {
            $_ -notin $groupB
        }
)

$onlyInA
```

**Find values only in the second array:**

```powershell
$onlyInB = @(
    $groupB |
        Where-Object {
            $_ -notin $groupA
        }
)

$onlyInB
```

**Use Compare-Object:**

```powershell
Compare-Object `
    -ReferenceObject $groupA `
    -DifferenceObject $groupB
```

`Compare-Object` uses `<=` to identify values found only in the reference collection and `=>` for values found only in the difference collection.

# 🗁 Arrays vs Hashtables vs Generic Lists

| Feature | Array | Hashtable | Generic List |
|---|---|---|---|
| Data structure | Ordered collection | Key-value collection | Resizable collection |
| Access method | Numeric index | Key | Numeric index |
| Duplicate values | Allowed | Values can repeat; keys must be unique | Allowed |
| Adding elements | Creates a new array | Add or assign a key | `.Add()` |
| Removing elements | Create a replacement array | `.Remove()` | `.Remove()` or `.RemoveAt()` |
| Lookup | Index or search | Key lookup | Index or search |
| Insertion order | Preserved | Not guaranteed for standard hashtables | Preserved |
| Best use | Fixed collections | Configuration and mappings | Frequently changing collections |

# 🗁 Common Mistakes

**Assuming array indexing starts at one:**

```powershell
$users = @("Alice", "Bob", "Charlie")

$users[1]
```

The result is `Bob`, not `Alice`.

**Accessing a nonexistent array index:**

```powershell
$users = @("Alice", "Bob")

$users[5]
```

Use `.Count` or `.Length` to check the valid range before accessing an index.

**Confusing array concatenation with element modification:**

```powershell
$numbers = @(10, 20)

$numbers += 30
```

This creates a new array rather than resizing the original array in place.

**Using duplicate hashtable keys:**

```powershell
$user = @{
    Name = "Alice"
    Name = "Bob"
}
```

A hashtable cannot contain two distinct entries with the same key. The later value takes precedence in a hashtable literal.

**Assuming standard hashtable order:**

```powershell
$config = @{
    First = 1
    Second = 2
    Third = 3
}
```

Do not depend on the enumeration order of a standard hashtable. Use `[ordered]@{}` when insertion order matters.

**Modifying a collection while enumerating it:**

Avoid removing entries from a collection inside a loop that is directly enumerating that same collection.

Prefer iterating over a separate snapshot of the keys:

```powershell
foreach ($key in @($config.Keys)) {
    if ($key -like "Temp*") {
        $config.Remove($key)
    }
}
```

**Forgetting array unrolling:**

```powershell
function Get-Items {
    @("Alice")
}

$result = Get-Items
```

A single output item may be received as a scalar. Use an explicit array wrapper or unary comma when preserving array identity is necessary.

**Using arrays for frequently changing collections:**

Repeated `+=` operations can become inefficient for large collections. Use a generic list when frequent additions and removals are required.

# 🗁 Best Practices

* Use arrays for ordered collections of values.
* Use hashtables for key-value mappings and configuration data.
* Use `[ordered]@{}` when insertion order matters.
* Use generic lists for collections that frequently grow or shrink.
* Use descriptive variable names that identify the collection's purpose.
* Use zero-based indexing correctly.
* Check `.Count` or `.Length` before accessing potentially missing elements.
* Use `Where-Object` for filtering pipeline collections.
* Use `Sort-Object` for predictable sorting.
* Use `.ContainsKey()` before accessing optional hashtable entries.
* Prefer `[PSCustomObject]` for structured output and reporting.
* Use `ConvertTo-Json` and `ConvertFrom-Json` for JSON configuration workflows.
* Specify `-Depth` when serializing nested objects to JSON.
* Avoid modifying collections while directly enumerating them.
* Avoid repeated array concatenation for large datasets.
* Use typed collections when the expected data type is known.
* Use case-sensitive collections only when the application requires case-sensitive keys.
* Do not store sensitive credentials in ordinary hashtables or plaintext configuration files.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Files and Directories](./06-files-and-directories.md)
* [PowerShell Processes and Services](./07-processes-and-services.md)
* [PowerShell System Administration](./10-system-administration.md)
