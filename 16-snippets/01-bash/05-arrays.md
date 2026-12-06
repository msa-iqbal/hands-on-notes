# Bash Arrays

An array is a variable that stores multiple values under a single name. Instead of creating separate variables for related data, you can group the values into an array and access them using indexes.

Bash supports two types of arrays:

* **Indexed arrays:** Store values using numerical indexes.
* **Associative arrays:** Store values using named keys.

Arrays are useful for:

* Storing lists of filenames and directories.
* Managing collections of configuration values.
* Processing command-line arguments.
* Iterating over multiple values.
* Managing server names, IP addresses, and service lists.
* Building reusable automation scripts.

# 🗁 Indexed Arrays

An indexed array stores values using numerical indexes.

Bash arrays use zero-based indexing, meaning the first element has index `0`.

Example:

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

echo "${fruits[0]}"
echo "${fruits[1]}"
echo "${fruits[2]}"
```

Output:

```text
Apple
Banana
Orange
```

The array `fruits` contains three elements.

| Index | Value |
|---|---|
| `0` | Apple |
| `1` | Banana |
| `2` | Orange |

# 🗁 Declaring an Array

Use parentheses to initialize an indexed array.

```bash
#!/usr/bin/env bash

colors=("Red" "Green" "Blue")
numbers=(10 20 30 40)
servers=("web01" "db01" "app01")
```

You can also declare an empty indexed array.

```bash
declare -a users
```

The `-a` option explicitly declares an indexed array.

# 🗁 Creating an Array with Individual Assignments

You can assign elements individually using their indexes.

```bash
#!/usr/bin/env bash

fruits[0]="Apple"
fruits[1]="Banana"
fruits[2]="Orange"

printf '%s\n' "${fruits[@]}"
```

Output:

```text
Apple
Banana
Orange
```

Bash automatically creates the indexed array when you assign a value using an indexed element.

# 🗁 Accessing Array Elements

Use the array name followed by an index inside square brackets.

```bash
#!/usr/bin/env bash

languages=("Bash" "Python" "JavaScript")

echo "${languages[0]}"
echo "${languages[1]}"
echo "${languages[2]}"
```

Output:

```text
Bash
Python
JavaScript
```

Always use braces around array references.

```bash
${array[index]}
```

Quoting the expansion is generally recommended:

```bash
"${array[index]}"
```

This preserves spaces and prevents unwanted word splitting and pathname expansion.

# 🗁 Accessing All Array Elements

Use `[@]` to expand all array elements individually.

```bash
#!/usr/bin/env bash

servers=("web01" "db01" "app01")

echo "${servers[@]}"
```

Output:

```text
web01 db01 app01
```

Use `"${array[@]}"` when passing array elements to commands or iterating over them.

Example:

```bash
for server in "${servers[@]}"; do
    echo "Server: $server"
done
```

Each element remains a separate value, including elements containing spaces.

# 🗁 Difference Between @ and *

Bash supports two special array expansions:

* `${array[@]}`
* `${array[*]}`

Their behavior differs when quoted.

Example:

```bash
#!/usr/bin/env bash

items=("Red Apple" "Green Apple" "Orange")

printf 'Using @:\n'
printf '<%s>\n' "${items[@]}"

printf 'Using *:\n'
printf '<%s>\n' "${items[*]}"
```

Output:

```text
Using @:
<Red Apple>
<Green Apple>
<Orange>

Using *:
<Red Apple Green Apple Orange>
```

| Expansion | Behavior |
|---|---|
| `"${array[@]}"` | Expands each element as a separate argument |
| `"${array[*]}"` | Expands all elements as one argument, joined by the first character of `IFS` |
| `${array[@]}` | Unquoted expansion is subject to word splitting and pathname expansion |
| `${array[*]}` | Unquoted expansion is subject to word splitting and pathname expansion |

For most array-processing operations, prefer `"${array[@]}"`.

# 🗁 Counting Array Elements

Use `${#array[@]}` to count the number of assigned array elements.

Example:

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

echo "Total fruits: ${#fruits[@]}"
```

Output:

```text
Total fruits: 3
```

The number of elements is not necessarily the highest index plus one because Bash arrays can contain gaps.

Example:

```bash
#!/usr/bin/env bash

numbers[0]=10
numbers[5]=60

echo "Element count: ${#numbers[@]}"
echo "Highest index: ${!numbers[@]}"
```

Output:

```text
Element count: 2
Highest index: 0 5
```

# 🗁 Finding Array Indexes

Use `${!array[@]}` to retrieve the indexes of all assigned elements.

Example:

```bash
#!/usr/bin/env bash

servers[0]="web01"
servers[2]="db01"
servers[5]="app01"

echo "Indexes: ${!servers[@]}"
```

Output:

```text
Indexes: 0 2 5
```

This is useful when processing sparse arrays.

# 🗁 Updating Array Elements

Assign a new value to an existing index to update an element.

Example:

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

fruits[1]="Mango"

printf '%s\n' "${fruits[@]}"
```

Output:

```text
Apple
Mango
Orange
```

The existing value at index `1` is replaced.

# 🗁 Adding Elements to an Array

Use `+=` to append new elements to an indexed array.

Example:

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana")

fruits+=("Orange")
fruits+=("Mango")

printf '%s\n' "${fruits[@]}"
```

Output:

```text
Apple
Banana
Orange
Mango
```

You can also append multiple elements in one operation.

```bash
fruits+=("Grapes" "Pineapple")
```

# 🗁 Inserting Elements at a Specific Index

Bash does not provide a dedicated array insertion operation that automatically shifts existing indexes.

You can assign a value to a specific index, but this does not move other elements.

Example:

```bash
#!/usr/bin/env bash

numbers=(10 20 30)

numbers[5]=60

printf '%s\n' "${numbers[@]}"
```

Output:

```text
10
20
30
60
```

The array now contains an element at index `5`, with indexes `3` and `4` unassigned.

For ordered insertion, construct a new array.

Example:

```bash
#!/usr/bin/env bash

numbers=(10 20 30)

new_numbers=(
    "${numbers[@]:0:1}"
    15
    "${numbers[@]:1}"
)

printf '%s\n' "${new_numbers[@]}"
```

Output:

```text
10
15
20
30
```

# 🗁 Removing Array Elements

Use `unset` to remove an individual array element.

Example:

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

unset 'fruits[1]'

printf '%s\n' "${fruits[@]}"
```

Output:

```text
Apple
Orange
```

Removing an element does not automatically reindex the remaining elements.

Example:

```bash
#!/usr/bin/env bash

numbers=(10 20 30)

unset 'numbers[1]'

echo "Indexes: ${!numbers[@]}"
```

Output:

```text
Indexes: 0 2
```

# 🗁 Clearing an Entire Array

Use `unset` with the array name to remove the array.

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

unset fruits

echo "Element count: ${#fruits[@]}"
```

Output:

```text
Element count: 0
```

You can also assign an empty array.

```bash
fruits=()
```

This clears the existing elements while retaining the array variable.

# 🗁 Array Slicing

Array slicing extracts a portion of an array.

Syntax:

```bash
${array[@]:offset:length}
```

Where:

* `offset` specifies the starting position.
* `length` specifies the number of elements to extract.

Example:

```bash
#!/usr/bin/env bash

numbers=(10 20 30 40 50 60)

echo "${numbers[@]:1:3}"
```

Output:

```text
20 30 40
```

The slice starts at index `1` and extracts three elements.

You can omit the length to extract all remaining elements.

```bash
echo "${numbers[@]:2}"
```

Output:

```text
30 40 50 60
```

# 🗁 Copying an Array

Use array expansion to create a copy.

Example:

```bash
#!/usr/bin/env bash

original=("Apple" "Banana" "Orange")

copy=("${original[@]}")

copy[0]="Mango"

echo "Original: ${original[@]}"
echo "Copy: ${copy[@]}"
```

Output:

```text
Original: Apple Banana Orange
Copy: Mango Banana Orange
```

The original array remains unchanged.

This is a shallow copy of the array's values, which is sufficient because Bash array elements are strings.

# 🗁 Iterating Through an Array

Use a `for` loop with `"${array[@]}"` to process every element.

Example:

```bash
#!/usr/bin/env bash

languages=("Bash" "Python" "JavaScript" "TypeScript")

for language in "${languages[@]}"; do
    echo "Language: $language"
done
```

Output:

```text
Language: Bash
Language: Python
Language: JavaScript
Language: TypeScript
```

This is the preferred approach for ordinary array iteration.

# 🗁 Iterating Through Array Indexes

Use `${!array[@]}` to iterate over the assigned indexes.

Example:

```bash
#!/usr/bin/env bash

servers[0]="web01"
servers[2]="db01"
servers[5]="app01"

for index in "${!servers[@]}"; do
    printf 'Index: %s, Server: %s\n' "$index" "${servers[$index]}"
done
```

Output:

```text
Index: 0, Server: web01
Index: 2, Server: db01
Index: 5, Server: app01
```

This approach is especially useful for sparse arrays.

# 🗁 Iterating with a C-Style for Loop

For arrays with consecutive indexes, you can use a C-style loop.

Example:

```bash
#!/usr/bin/env bash

numbers=(10 20 30 40)

for ((i = 0; i < ${#numbers[@]}; i++)); do
    echo "${numbers[i]}"
done
```

Output:

```text
10
20
30
40
```

This loop assumes the array uses consecutive indexes starting at zero.

For sparse arrays, iterate over `"${!numbers[@]}"` instead.

# 🗁 Reading User Input into an Array

Use `read -a` to read whitespace-separated input into an indexed array.

Example:

```bash
#!/usr/bin/env bash

read -r -a fruits -p "Enter fruits: "

echo "You entered:"

for fruit in "${fruits[@]}"; do
    echo "$fruit"
done
```

Example input:

```text
Apple Banana Orange
```

Output:

```text
You entered:
Apple
Banana
Orange
```

The `-a` option assigns the input words to an indexed array.

This method splits input according to `IFS`. It does not preserve arbitrary spaces inside individual values.

# 🗁 Reading Lines into an Array

Use `mapfile` or its synonym `readarray` to read lines from standard input into an indexed array.

Example:

```bash
#!/usr/bin/env bash

mapfile -t names <<EOF
Alice
Bob
Charlie
EOF

printf '%s\n' "${names[@]}"
```

Output:

```text
Alice
Bob
Charlie
```

The `-t` option removes trailing newline characters from the input lines.

You can also read a file:

```bash
mapfile -t users < users.txt
```

This is useful when each line represents one array element.

# 🗁 Reading Command Output into an Array

Use process substitution with `mapfile` to capture command output line by line.

Example:

```bash
#!/usr/bin/env bash

mapfile -t files < <(find . -maxdepth 1 -type f -printf '%f\n')

for file in "${files[@]}"; do
    printf 'File: %s\n' "$file"
done
```

Each output line becomes an array element.

For arbitrary filenames, newline-delimited output is not fully safe because filenames can contain newline characters.

Use a null-delimited approach when processing arbitrary filenames:

```bash
#!/usr/bin/env bash

mapfile -d '' -t files < <(find . -maxdepth 1 -type f -print0)

for file in "${files[@]}"; do
    printf 'File: %s\n' "$file"
done
```

The `-d ''` option tells Bash `mapfile` to use the null character as the delimiter.

# 🗁 Associative Arrays

An associative array stores values using named keys instead of numerical indexes.

Associative arrays are useful for representing key-value data.

Declare an associative array using `declare -A`.

Example:

```bash
#!/usr/bin/env bash

declare -A user

user[name]="Alice"
user[role]="Administrator"
user[department]="IT"

echo "${user[name]}"
echo "${user[role]}"
echo "${user[department]}"
```

Output:

```text
Alice
Administrator
IT
```

Associative arrays require Bash 4.0 or later.

Declare the array before assigning its elements.

# 🗁 Initializing Associative Arrays

You can initialize an associative array using key-value pairs.

Example:

```bash
#!/usr/bin/env bash

declare -A server=(
    [hostname]="web01"
    [ip]="192.168.1.10"
    [role]="Web Server"
)

echo "Hostname: ${server[hostname]}"
echo "IP: ${server[ip]}"
echo "Role: ${server[role]}"
```

Output:

```text
Hostname: web01
IP: 192.168.1.10
Role: Web Server
```

Associative arrays are convenient for configuration data.

# 🗁 Accessing Associative Array Values

Use the key inside square brackets.

```bash
#!/usr/bin/env bash

declare -A config=(
    [environment]="production"
    [port]="8080"
)

echo "${config[environment]}"
echo "${config[port]}"
```

Output:

```text
production
8080
```

Quote associative array expansions to preserve values containing spaces.

```bash
echo "${config[environment]}"
```

# 🗁 Listing Associative Array Keys

Use `${!array[@]}` to retrieve all assigned keys.

Example:

```bash
#!/usr/bin/env bash

declare -A user=(
    [name]="Alice"
    [role]="Admin"
    [department]="IT"
)

echo "Keys: ${!user[@]}"
```

Output order is not guaranteed.

To process every key:

```bash
for key in "${!user[@]}"; do
    printf '%s\n' "$key"
done
```

Associative arrays do not guarantee a particular iteration order.

# 🗁 Listing Associative Array Values

Use `"${array[@]}"` to retrieve all associative array values.

Example:

```bash
#!/usr/bin/env bash

declare -A user=(
    [name]="Alice"
    [role]="Admin"
    [department]="IT"
)

for value in "${user[@]}"; do
    echo "$value"
done
```

Output order is not guaranteed.

# 🗁 Counting Associative Array Elements

Use `${#array[@]}` to count the number of assigned key-value pairs.

Example:

```bash
#!/usr/bin/env bash

declare -A server=(
    [hostname]="web01"
    [ip]="192.168.1.10"
    [status]="active"
)

echo "Total entries: ${#server[@]}"
```

Output:

```text
Total entries: 3
```

# 🗁 Updating Associative Array Values

Assign a new value using an existing key.

Example:

```bash
#!/usr/bin/env bash

declare -A user=(
    [name]="Alice"
    [role]="User"
)

user[role]="Administrator"

echo "Role: ${user[role]}"
```

Output:

```text
Role: Administrator
```

# 🗁 Adding Associative Array Entries

Assign a value to a new key.

Example:

```bash
#!/usr/bin/env bash

declare -A config

config[host]="localhost"
config[port]="8080"
config[environment]="development"

echo "${config[host]}"
echo "${config[port]}"
echo "${config[environment]}"
```

Associative arrays automatically add previously unused keys when values are assigned.

# 🗁 Removing Associative Array Entries

Use `unset` with the key to remove an individual entry.

Example:

```bash
#!/usr/bin/env bash

declare -A user=(
    [name]="Alice"
    [role]="Admin"
    [department]="IT"
)

unset 'user[department]'

echo "Keys: ${!user[@]}"
```

The `department` entry is removed.

To clear the entire associative array:

```bash
unset user
```

Or assign an empty associative array:

```bash
user=()
```

# 🗁 Checking Whether an Array Element Exists

Use `[[ -v array[index] ]]` to check whether an array element is assigned.

Example with an indexed array:

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

if [[ -v 'fruits[1]' ]]; then
    echo "Element exists."
else
    echo "Element does not exist."
fi
```

Example with an associative array:

```bash
#!/usr/bin/env bash

declare -A user=(
    [name]="Alice"
    [role]="Admin"
)

if [[ -v 'user[role]' ]]; then
    echo "Role is defined."
else
    echo "Role is missing."
fi
```

This checks whether the element exists, even if its value is an empty string.

# 🗁 Searching an Indexed Array

You can search for a value by iterating through the array.

Example:

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

search="Banana"
found=false

for fruit in "${fruits[@]}"; do
    if [[ "$fruit" == "$search" ]]; then
        found=true
        break
    fi
done

if [[ "$found" == true ]]; then
    echo "$search found."
else
    echo "$search not found."
fi
```

Output:

```text
Banana found.
```

This approach supports exact string matching.

# 🗁 Searching an Associative Array by Key

Use `[[ -v array[key] ]]` to check whether a key exists.

Example:

```bash
#!/usr/bin/env bash

declare -A services=(
    [nginx]="active"
    [mysql]="active"
    [redis]="inactive"
)

service="nginx"

if [[ -v "services[$service]" ]]; then
    echo "$service is registered."
else
    echo "$service is not registered."
fi
```

Output:

```text
nginx is registered.
```

For keys containing unusual characters, take care to quote and validate the key appropriately.

# 🗁 Sorting an Indexed Array

Bash does not provide a built-in sorting operation for arrays.

You can use external commands such as `sort`.

Example:

```bash
#!/usr/bin/env bash

fruits=("Orange" "Apple" "Banana")

mapfile -t sorted_fruits < <(
    printf '%s\n' "${fruits[@]}" | sort
)

printf '%s\n' "${sorted_fruits[@]}"
```

Output:

```text
Apple
Banana
Orange
```

This line-oriented method is suitable for values that do not contain newline characters.

For arbitrary strings, use a representation that safely preserves record boundaries.

# 🗁 Reversing an Array

You can reverse an array by iterating over its indexes in reverse order.

Example:

```bash
#!/usr/bin/env bash

numbers=(10 20 30 40 50)

for ((i = ${#numbers[@]} - 1; i >= 0; i--)); do
    echo "${numbers[i]}"
done
```

Output:

```text
50
40
30
20
10
```

This example assumes consecutive indexes starting at zero.

For sparse arrays, use the assigned indexes and reverse their order with an appropriate sorting operation.

# 🗁 Joining Array Elements

Use `IFS` with `"${array[*]}"` to join array elements into a single string.

Example:

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

IFS=", "
joined="${fruits[*]}"

echo "$joined"
```

Output:

```text
Apple, Banana, Orange
```

The first character of `IFS` is used as the separator for quoted `"${array[*]}"`.

The assignment to `IFS` in this example affects the current shell. To limit its scope, use a subshell or a local variable in a function.

Example:

```bash
join_array() {
    local IFS=", "
    printf '%s' "$*"
}

fruits=("Apple" "Banana" "Orange")

join_array "${fruits[@]}"
```

# 🗁 Splitting a String into an Array

Use `read -a` to split a string into an indexed array according to `IFS`.

Example:

```bash
#!/usr/bin/env bash

text="Apple,Banana,Orange"

IFS=',' read -r -a fruits <<< "$text"

printf '%s\n' "${fruits[@]}"
```

Output:

```text
Apple
Banana
Orange
```

The `IFS` variable defines the delimiter used by `read`.

# 🗁 Arrays and Command-Line Arguments

The special parameter `"$@"` represents the positional arguments passed to a script.

You can copy these arguments into an indexed array.

Example:

```bash
#!/usr/bin/env bash

arguments=("$@")

echo "Total arguments: ${#arguments[@]}"

for argument in "${arguments[@]}"; do
    printf 'Argument: %s\n' "$argument"
done
```

Run:

```bash
bash script.sh apple banana "green apple"
```

Output:

```text
Total arguments: 3
Argument: apple
Argument: banana
Argument: green apple
```

This makes it convenient to manipulate command-line arguments as an array.

# 🗁 Passing Arrays to Functions

Bash functions do not have a dedicated array parameter syntax.

Pass array elements as arguments using `"${array[@]}"`.

Example:

```bash
#!/usr/bin/env bash

show_items() {
    local item

    for item in "$@"; do
        echo "$item"
    done
}

fruits=("Apple" "Banana" "Orange")

show_items "${fruits[@]}"
```

Output:

```text
Apple
Banana
Orange
```

This is a convenient way to pass an array to a function when the function only needs the element values.

# 🗁 Returning Arrays from Functions

Functions can produce line-oriented output that can be captured into an array with `mapfile`.

Example:

```bash
#!/usr/bin/env bash

get_servers() {
    printf '%s\n' "web01" "db01" "app01"
}

mapfile -t servers < <(get_servers)

printf '%s\n' "${servers[@]}"
```

Output:

```text
web01
db01
app01
```

For arbitrary values that may contain newlines, use null-delimited output and `mapfile -d ''`.

# 🗁 Nested Arrays

Bash does not support true multidimensional arrays or arrays containing other arrays as native data structures.

You can simulate structured data using associative arrays, naming conventions, or indexed keys.

For example:

```bash
#!/usr/bin/env bash

declare -A server_name
declare -A server_ip

server_name[web]="Web Server"
server_ip[web]="192.168.1.10"

server_name[db]="Database Server"
server_ip[db]="192.168.1.20"

echo "${server_name[web]}: ${server_ip[web]}"
echo "${server_name[db]}: ${server_ip[db]}"
```

Output:

```text
Web Server: 192.168.1.10
Database Server: 192.168.1.20
```

For more complex structured data, consider JSON and a tool such as `jq`.

# 🗁 Array Expansion and Parameter Manipulation

Bash provides several parameter expansion operations for arrays.

**Array element length:**

```bash
#!/usr/bin/env bash

fruits=("Apple" "Banana" "Orange")

echo "${#fruits[0]}"
```

Output:

```text
5
```

This returns the number of characters in the selected element.

**Array element substring:**

```bash
#!/usr/bin/env bash

word="JavaScript"

echo "${word:0:4}"
```

Output:

```text
Java
```

This is string slicing rather than array slicing.

**Array slicing:**

```bash
numbers=(10 20 30 40 50)

echo "${numbers[@]:1:3}"
```

Output:

```text
20 30 40
```

# 🗁 Practical Example: Server List

Store multiple server names in an array and process them.

```bash
#!/usr/bin/env bash

servers=(
    "web01"
    "web02"
    "db01"
    "app01"
)

for server in "${servers[@]}"; do
    printf 'Checking server: %s\n' "$server"
done
```

Output:

```text
Checking server: web01
Checking server: web02
Checking server: db01
Checking server: app01
```

# 🗁 Practical Example: Service Status Monitoring

Use an array to check several systemd services.

```bash
#!/usr/bin/env bash

services=("ssh" "cron" "nginx")

for service in "${services[@]}"; do
    if systemctl is-active --quiet "$service"; then
        printf '[ACTIVE] %s\n' "$service"
    else
        printf '[INACTIVE] %s\n' "$service"
    fi
done
```

This script checks each service and reports its current active state.

# 🗁 Practical Example: Associative Configuration

Associative arrays are useful for storing application configuration.

```bash
#!/usr/bin/env bash

declare -A config=(
    [APP_NAME]="Inventory"
    [APP_ENV]="production"
    [APP_PORT]="8080"
    [APP_HOST]="127.0.0.1"
)

printf 'Application: %s\n' "${config[APP_NAME]}"
printf 'Environment: %s\n' "${config[APP_ENV]}"
printf 'Host: %s\n' "${config[APP_HOST]}"
printf 'Port: %s\n' "${config[APP_PORT]}"
```

Output:

```text
Application: Inventory
Environment: production
Host: 127.0.0.1
Port: 8080
```

# 🗁 Practical Example: User Management

Use an associative array to represent a user's properties.

```bash
#!/usr/bin/env bash

declare -A user=(
    [username]="admin"
    [role]="administrator"
    [department]="IT"
    [status]="active"
)

for key in "${!user[@]}"; do
    printf '%s: %s\n' "$key" "${user[$key]}"
done
```

Output order is not guaranteed.

# 🗁 Practical Example: File Extension Collection

Collect file extensions from a directory.

```bash
#!/usr/bin/env bash

directory="${1:-.}"

declare -A extensions=()

while IFS= read -r -d '' file; do
    filename="${file##*/}"

    if [[ "$filename" == *.* ]]; then
        extension="${filename##*.}"
    else
        extension="[no extension]"
    fi

    ((extensions["$extension"] += 1))
done < <(find "$directory" -maxdepth 1 -type f -print0)

for extension in "${!extensions[@]}"; do
    printf '%s: %s\n' "$extension" "${extensions[$extension]}"
done
```

This example counts files by extension in the specified directory.

The null-delimited `find` output preserves filenames containing spaces and newline characters.

# 🗁 Practical Example: Disk Usage Report

Use an array to monitor several filesystem mount points.

```bash
#!/usr/bin/env bash

filesystems=(
    "/"
    "/home"
    "/var"
)

for filesystem in "${filesystems[@]}"; do
    if [[ ! -e "$filesystem" ]]; then
        printf '[SKIP] %s does not exist.\n' "$filesystem"
        continue
    fi

    usage=$(df -P "$filesystem" | awk 'NR == 2 {print $5}')

    printf '%-15s %s\n' "$filesystem" "$usage"
done
```

Output depends on the system's mounted filesystems.

# 🗁 Practical Example: Menu-Driven Script

Arrays can store menu options for interactive scripts.

```bash
#!/usr/bin/env bash

options=(
    "Show Date"
    "Show Hostname"
    "Show Current Directory"
    "Exit"
)

echo "Select an option:"

for index in "${!options[@]}"; do
    printf '%s. %s\n' "$((index + 1))" "${options[$index]}"
done

read -r -p "Choice: " choice

case "$choice" in
    1)
        date
        ;;
    2)
        hostname
        ;;
    3)
        pwd
        ;;
    4)
        echo "Exiting."
        ;;
    *)
        echo "Invalid choice."
        exit 1
        ;;
esac
```

The array stores the menu labels, while `case` handles the selected action.

# 🗁 Practical Example: Backup Targets

Use an array to manage multiple backup targets.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

sources=(
    "$HOME/Documents"
    "$HOME/Pictures"
    "$HOME/Projects"
)

destination="./backups"

mkdir -p -- "$destination"

for source in "${sources[@]}"; do
    if [[ ! -e "$source" ]]; then
        printf '[SKIP] Source not found: %s\n' "$source" >&2
        continue
    fi

    archive_name="$(basename -- "$source")_$(date +%Y%m%d).tar.gz"

    if tar -czf "$destination/$archive_name" -C "$(dirname -- "$source")" "$(basename -- "$source")"; then
        printf '[SUCCESS] %s\n' "$archive_name"
    else
        printf '[ERROR] Backup failed: %s\n' "$source" >&2
    fi
done
```

This example processes several directories using one reusable loop.

# 🗁 Bash Array Limitations

Bash arrays are useful for shell automation, but they have some limitations:

* Bash does not provide native multidimensional arrays.
* Indexed arrays can be sparse.
* Associative arrays do not guarantee iteration order.
* Arrays cannot directly store arbitrary binary data.
* Bash array elements are strings.
* Array handling differs across shell implementations.
* Associative arrays require Bash 4.0 or later.
* Arrays cannot be exported directly as ordinary environment variables.
* Command substitution can alter trailing newline characters in captured output.

For complex structured data, use a suitable serialization format such as JSON.

# 🗁 Common Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Using an unquoted array expansion | Word splitting and pathname expansion can occur | Use `"${array[@]}"` |
| Confusing `[@]` and `[*]` | Arguments may be combined unexpectedly | Understand quoted expansion behavior |
| Assuming indexes start at one | Bash uses zero-based indexing | Start from index `0` |
| Assuming arrays are always consecutive | Sparse indexes are valid | Use `${!array[@]}` |
| Using an undeclared associative array | Keys may be interpreted as indexed elements | Use `declare -A` |
| Assuming associative key order | Iteration order is not guaranteed | Sort keys when order matters |
| Removing an element and expecting reindexing | Other indexes remain unchanged | Rebuild the array if necessary |
| Using `for item in ${array[@]}` | Values containing spaces are split | Use `for item in "${array[@]}"` |
| Using line-based file processing for arbitrary filenames | Newline characters can break records | Use null-delimited processing |
| Assuming arrays can be exported | Environment variables are strings | Serialize values when passing them to child processes |

# 🗁 Best Practices

1. Use indexed arrays for ordered collections.
2. Use associative arrays for key-value data.
3. Declare associative arrays with `declare -A`.
4. Quote array expansions using `"${array[@]}"`.
5. Use `${#array[@]}` to count assigned elements.
6. Use `${!array[@]}` to retrieve assigned indexes or keys.
7. Prefer `mapfile` for reading line-oriented input.
8. Use null-delimited input when processing arbitrary filenames.
9. Validate indexes and associative keys before accessing them.
10. Avoid assuming associative arrays have a fixed iteration order.
11. Use functions to encapsulate reusable array operations.
12. Keep arrays focused on one type of information.
13. Use JSON for complex structured data.
14. Remember that Bash arrays are not supported by every POSIX shell.

# 🗁 Summary

Bash arrays allow multiple values to be stored and processed through a single variable.

Important concepts include:

* Indexed and associative arrays.
* Declaring and initializing arrays.
* Accessing and updating elements.
* Adding and removing values.
* Counting elements and retrieving indexes.
* Array slicing and copying.
* Iterating through arrays.
* Reading input into arrays.
* Associative array key-value operations.
* Searching, sorting, and joining values.
* Passing arrays to functions.
* Practical automation with arrays.

Indexed arrays are ideal for ordered collections, while associative arrays are useful for named key-value data. Understanding array expansion and quoting is essential for writing reliable Bash scripts.
