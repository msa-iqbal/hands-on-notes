# jq Functions

Functions in `jq` allow you to encapsulate reusable filters and perform complex JSON transformations with cleaner, more maintainable expressions.

jq provides many built-in functions for working with strings, arrays, objects, numbers, and JSON values. It also allows you to define custom functions using the `def` keyword.

Functions are especially useful when:

* The same transformation is needed multiple times.
* JSON processing logic becomes complex.
* You want to simplify long jq expressions.
* You need reusable data-processing operations.
* You want to build maintainable command-line scripts.

# 🗁 Understanding Built-in Functions

jq includes built-in functions that operate on JSON values.

Example JSON:

```json
{
  "name": "Alice",
  "age": 28,
  "skills": ["JavaScript", "Python", "Docker"]
}
```

**Get the length of a string:**

```bash
jq '.name | length' user.json
```

**Get the number of array elements:**

```bash
jq '.skills | length' user.json
```

**Convert a string to uppercase:**

```bash
jq '.name | ascii_upcase' user.json
```

**Check whether a property exists:**

```bash
jq '. | has("name")' user.json
```

# 🗁 Defining Custom Functions

Use the `def` keyword to define a custom function.

Syntax:

```jq
def function_name:
  filter_expression;
```

Example:

```bash
jq 'def greet: "Hello, World!"; greet' user.json
```

Output:

```json
"Hello, World!"
```

A function definition does not produce output by itself. The function must be called to execute its filter.

**Define and call a function:**

```bash
jq '
  def get_name:
    .name;

  get_name
' user.json
```

Output:

```json
"Alice"
```

# 🗁 Functions with Arguments

Custom functions can accept arguments.

Syntax:

```jq
def function_name($argument):
  filter_expression;
```

Example:

```bash
jq '
  def add_tax($rate):
    .price * (1 + $rate);

  .price as $original |
  {
    original: $original,
    total: ($original | add_tax(0.15))
  }
' product.json
```

Given:

```json
{
  "price": 100
}
```

Output:

```json
{
  "original": 100,
  "total": 115
}
```

**Function with multiple arguments:**

```bash
jq '
  def calculate_total($price; $quantity):
    $price * $quantity;

  calculate_total(25; 4)
' data.json
```

Output:

```json
100
```

In jq function definitions, arguments are separated by semicolons.

# 🗁 Understanding Function Arguments and Inputs

A jq function receives its input from the pipeline.

Example:

```jq
def double:
  . * 2;

10 | double
```

Output:

```json
20
```

The function receives `10` as its input and multiplies it by two.

Arguments are different: they provide additional values to the function.

```jq
def multiply_by($factor):
  . * $factor;

10 | multiply_by(5)
```

Output:

```json
50
```

Here:

* `.` represents the function's input.
* `$factor` represents the argument value.

# 🗁 Reusable String Functions

Custom functions can simplify repeated string transformations.

**Convert a string to uppercase:**

```bash
jq '
  def uppercase:
    ascii_upcase;

  .name | uppercase
' user.json
```

**Normalize whitespace:**

```bash
jq '
  def normalize:
    gsub("^\\s+|\\s+$"; "");

  .name | normalize
' user.json
```

**Create a full name:**

```bash
jq '
  def full_name:
    "\(.first_name) \(.last_name)";

  full_name
' user.json
```

**Replace spaces with hyphens:**

```bash
jq '
  def slugify:
    ascii_downcase | gsub("\\s+"; "-");

  .title | slugify
' article.json
```

These functions can be reused across different JSON transformations.

# 🗁 Reusable Array Functions

Custom functions are useful for array processing.

**Calculate the average:**

```bash
jq '
  def average:
    if length == 0 then
      null
    else
      add / length
    end;

  .numbers | average
' data.json
```

**Remove duplicate values:**

```bash
jq '
  def remove_duplicates:
    unique;

  .numbers | remove_duplicates
' data.json
```

**Extract names from an array of objects:**

```bash
jq '
  def names:
    map(.name);

  .users | names
' users.json
```

**Filter active records:**

```bash
jq '
  def active_records:
    map(select(.active == true));

  .users | active_records
' users.json
```

# 🗁 Reusable Object Functions

Functions can simplify object manipulation.

**Extract selected properties:**

```bash
jq '
  def public_profile:
    {
      name: .name,
      email: .email
    };

  .user | public_profile
' data.json
```

**Remove sensitive properties:**

```bash
jq '
  def remove_sensitive:
    del(.password, .token, .secret);

  .user | remove_sensitive
' data.json
```

**Add a status property:**

```bash
jq '
  def add_status:
    . + {status: "active"};

  .user | add_status
' data.json
```

# 🗁 Conditional Functions

Functions can contain conditional expressions.

**Classify an employee by salary:**

```bash
jq '
  def salary_level:
    if . >= 7000 then
      "High"
    elif . >= 4000 then
      "Medium"
    else
      "Low"
    end;

  .salary | salary_level
' employee.json
```

**Determine account status:**

```bash
jq '
  def account_status:
    if .active == true then
      "Enabled"
    else
      "Disabled"
    end;

  .user | account_status
' data.json
```

**Validate a value:**

```bash
jq '
  def valid_age:
    if type == "number" and . >= 0 and . <= 120 then
      true
    else
      false
    end;

  .age | valid_age
' user.json
```

# 🗁 Functions with Multiple Filters

A function can combine multiple operations.

**Create a user summary:**

```bash
jq '
  def user_summary:
    {
      name: .name,
      email: .email,
      uppercase_name: (.name | ascii_upcase),
      skill_count: (.skills | length)
    };

  .users | map(user_summary)
' users.json
```

**Calculate an order summary:**

```bash
jq '
  def item_total:
    .price * .quantity;

  def order_total:
    [.items[] | item_total] | add;

  {
    customer: .customer,
    total: order_total
  }
' order.json
```

The `item_total` function receives each item as its input. The `order_total` function calculates the sum of all item totals.

# 🗁 Function Composition

Function composition allows you to combine functions into larger transformations.

Example:

```jq
def uppercase:
  ascii_upcase;

def add_prefix:
  "USER_" + .;

def format_username:
  uppercase | add_prefix;

"alice" | format_username
```

Output:

```json
"USER_ALICE"
```

The `format_username` function runs the uppercase transformation first and then adds a prefix.

**Compose multiple transformations:**

```bash
jq '
  def trim:
    gsub("^\\s+|\\s+$"; "");

  def lowercase:
    ascii_downcase;

  def create_slug:
    trim | lowercase | gsub("\\s+"; "-");

  .title | create_slug
' article.json
```

# 🗁 Recursive Functions

A recursive function calls itself to process nested or repeated structures.

Syntax:

```jq
def function_name:
  if condition then
    result
  else
    expression | function_name
  end;
```

**Calculate a factorial:**

```bash
jq '
  def factorial:
    if . <= 1 then
      1
    else
      . * ((. - 1) | factorial)
    end;

  5 | factorial
'
```

Output:

```json
120
```

**Calculate the sum of nested numeric values:**

```bash
jq '
  def recursive_sum:
    if type == "number" then
      .
    elif type == "array" then
      map(recursive_sum) | add
    elif type == "object" then
      [.[] | recursive_sum] | add
    else
      0
    end;

  .
  | recursive_sum
' nested.json
```

Example input:

```json
{
  "a": 10,
  "b": [20, 30],
  "c": {
    "d": 40
  }
}
```

Output:

```json
100
```

This function recursively traverses arrays and objects, adding numeric values while treating other JSON types as zero.

# 🗁 Scope and Variable Binding

jq variables are immutable bindings. They are introduced using `as` and remain available in the expression where they are bound.

Example:

```jq
.name as $username |
.age as $user_age |
{
  name: $username,
  age: $user_age
}
```

**Use variables inside a function:**

```bash
jq '
  def profile:
    .name as $name |
    .age as $age |
    {
      username: $name,
      years_old: $age
    };

  .user | profile
' data.json
```

**Pass a variable as an argument:**

```jq
def apply_discount($rate):
  .price * (1 - $rate);

. as $product |
$product | apply_discount(0.10)
```

Understanding variable scope helps prevent confusion in nested pipelines and function definitions.

# 🗁 Built-in Functions Reference

The following table summarizes frequently used jq functions.

| Function | Purpose |
|---|---|
| `length` | Returns the length of a value |
| `keys` | Returns sorted object keys or array indexes |
| `keys_unsorted` | Returns object keys without sorting |
| `values` | Returns object values |
| `has(key)` | Checks whether a key or index exists |
| `type` | Returns the JSON value type |
| `empty` | Produces no output |
| `select(condition)` | Keeps values matching a condition |
| `map(filter)` | Applies a filter to each array element |
| `map_values(filter)` | Transforms object values |
| `sort` | Sorts array values |
| `sort_by(filter)` | Sorts by a selected expression |
| `unique` | Sorts and removes duplicate values |
| `unique_by(filter)` | Removes duplicates based on a selected expression |
| `reverse` | Reverses an array or string |
| `flatten` | Flattens nested arrays |
| `add` | Adds or combines array elements |
| `group_by(filter)` | Groups array elements by a key |
| `min` | Returns the minimum value |
| `max` | Returns the maximum value |
| `min_by(filter)` | Returns the element with the minimum selected value |
| `max_by(filter)` | Returns the element with the maximum selected value |
| `ascii_upcase` | Converts ASCII letters to uppercase |
| `ascii_downcase` | Converts ASCII letters to lowercase |
| `split(separator)` | Splits a string |
| `join(separator)` | Joins array elements into a string |
| `gsub(regex; replacement)` | Replaces all matching substrings |
| `sub(regex; replacement)` | Replaces the first matching substring |
| `contains(value)` | Checks whether a value contains another value |
| `startswith(value)` | Checks whether a string starts with a prefix |
| `endswith(value)` | Checks whether a string ends with a suffix |
| `to_entries` | Converts an object into key/value entries |
| `from_entries` | Converts entries into an object |
| `with_entries(filter)` | Transforms object entries |

# 🗁 Creating Reusable jq Library Files

You can store custom functions in separate `.jq` files and reuse them across multiple commands.

Create a file named `functions.jq`:

```jq
def uppercase:
  ascii_upcase;

def full_name:
  "\(.first_name) \(.last_name)";

def average:
  if length == 0 then
    null
  else
    add / length
  end;
```

Run a function from the library:

```bash
jq -L . -f functions.jq -n '"alice" | uppercase'
```

A more practical approach is to create a jq program that imports the library.

Create `functions.jq`:

```jq
def uppercase:
  ascii_upcase;

def full_name:
  "\(.first_name) \(.last_name)";
```

Create `main.jq`:

```jq
include "functions";

.users
| map({
    name: (.name | uppercase),
    email: .email
  })
```

Run:

```bash
jq -L . -f main.jq users.json
```

The `-L` option adds a directory to jq's module search path. The `include` statement loads the library's definitions into the current program.

# 🗁 Importing jq Modules

For larger projects, jq supports modules that can expose reusable filters.

A module file named `user_utils.jq`:

```jq
module {
  "exports": [
    "uppercase",
    "user_summary"
  ]
};

def uppercase:
  ascii_upcase;

def user_summary:
  {
    name: .name,
    email: .email
  };
```

Import it in `main.jq`:

```jq
import "user_utils" as user_utils;

.users
| map(user_utils::user_summary)
```

Run:

```bash
jq -L . -f main.jq users.json
```

Module namespaces help avoid naming conflicts in larger jq projects.

# 🗁 Debugging Functions

When a custom function does not produce the expected output, test each part independently.

**Inspect the current value:**

```jq
. | debug
```

**Inspect a value with a label:**

```jq
.name | debug("USERNAME:")
```

**Check the input type:**

```jq
type
```

**Check for missing values:**

```jq
.name // "Missing name"
```

**Test a function independently:**

```bash
jq '
  def double:
    . * 2;

  10 | double
'
```

**Use `try` to catch errors:**

```bash
jq '
  def safe_increment:
    try (. + 1) catch null;

  .value | safe_increment
' data.json
```

The `debug` function writes diagnostic information to standard error, keeping it separate from normal JSON output.

# 🗁 Common Mistakes

**Mistake: Forgetting to call a function**

Incorrect:

```jq
def double:
  . * 2;
```

This only defines the function.

Correct:

```jq
def double:
  . * 2;

10 | double
```

**Mistake: Using commas instead of semicolons between arguments**

Incorrect:

```jq
def multiply($a, $b):
  $a * $b;
```

Correct:

```jq
def multiply($a; $b):
  $a * $b;
```

**Mistake: Confusing input with arguments**

```jq
def multiply($factor):
  . * $factor;

10 | multiply(5)
```

The input is `10`, and the argument is `5`.

**Mistake: Returning an empty array for an empty average without considering the expected result**

An empty array has no mathematical average. Return `null` or handle the empty case explicitly.

```jq
def average:
  if length == 0 then null else add / length end;
```

**Mistake: Forgetting to include the module search path**

If a module cannot be found, verify the directory and use:

```bash
jq -L ./lib -f main.jq data.json
```

# 🗁 Best Practices

* Give functions descriptive names.
* Keep each function focused on one responsibility.
* Use arguments for configurable behavior.
* Prefer built-in functions when they already solve the problem.
* Use `as` for readable variable bindings.
* Handle empty arrays and missing properties explicitly.
* Avoid unnecessary recursion for simple transformations.
* Test custom functions with representative JSON inputs.
* Store frequently reused functions in `.jq` files.
* Use modules for larger projects.
* Document complex function behavior with comments.
* Keep error handling explicit and predictable.

# 🗁 Practical Exercises

Use the following JSON data:

```json
{
  "users": [
    {
      "id": 1,
      "first_name": "Alice",
      "last_name": "Smith",
      "age": 28,
      "salary": 6000,
      "active": true
    },
    {
      "id": 2,
      "first_name": "Bob",
      "last_name": "Johnson",
      "age": 35,
      "salary": 4500,
      "active": true
    },
    {
      "id": 3,
      "first_name": "Charlie",
      "last_name": "Brown",
      "age": 22,
      "salary": 7000,
      "active": false
    }
  ]
}
```

Save it as `users.json`.

**Beginner Exercises**

1. Create a function named `get_full_name`.
2. Create a function named `uppercase` that converts strings to uppercase.
3. Create a function named `double` that doubles a number.
4. Create a function named `is_adult` that checks whether an age is at least 18.
5. Create a function that returns the number of elements in an array.

**Intermediate Exercises**

1. Create a function that calculates the average of an array.
2. Create a function that filters active users.
3. Create a function that returns users earning above a specified salary.
4. Create a function that generates a public user profile without the ID and salary.
5. Create a function that generates a summary containing the user's full name, age, and account status.

**Advanced Exercises**

 1. Create a function that calculates the total salary of active users.
 2. Create a reusable function that groups users by a specified property.
 3. Create a recursive function that sums all numbers in nested JSON data.
 4. Create a reusable slug-generation function.
 5. Create a separate jq library containing at least three reusable functions and import it into another jq program.

# 🗁 Exercise Solutions

**1. Get full name**

```jq
def get_full_name:
  "\(.first_name) \(.last_name)";

.users[]
| get_full_name
```

**2. Convert strings to uppercase**

```jq
def uppercase:
  ascii_upcase;

.users[].first_name
| uppercase
```

**3. Double a number**

```jq
def double:
  . * 2;

10 | double
```

**4. Check whether someone is an adult**

```jq
def is_adult:
  . >= 18;

.users[]
| .age
| is_adult
```

**5. Count array elements**

```jq
def count_items:
  length;

.users
| count_items
```

**6. Calculate average**

```jq
def average:
  if length == 0 then
    null
  else
    add / length
  end;

[.users[].salary]
| average
```

**7. Filter active users**

```jq
def active_users:
  map(select(.active == true));

.users
| active_users
```

**8. Filter users by salary**

```jq
def salary_above($minimum):
  map(select(.salary > $minimum));

.users
| salary_above(5000)
```

**9. Generate a public profile**

```jq
def public_profile:
  {
    first_name: .first_name,
    last_name: .last_name,
    age: .age,
    active: .active
  };

.users
| map(public_profile)
```

**10. Generate a user summary**

```jq
def user_summary:
  {
    full_name: "\(.first_name) \(.last_name)",
    age: .age,
    status: (
      if .active then "Active" else "Inactive" end
    )
  };

.users
| map(user_summary)
```

**11. Calculate total salary of active users**

```jq
def active_salary_total:
  map(select(.active))
  | map(.salary)
  | add // 0;

.users
| active_salary_total
```

**12. Group users by a property**

```jq
def group_users($property):
  group_by(.[$property]);

.users
| sort_by(.age)
| group_users("age")
```

For grouping by a string property such as department, use:

```jq
def group_users($property):
  group_by(.[$property]);

.users
| sort_by(.department)
| group_users("department")
```

The input must be sorted by the grouping expression before `group_by()` is applied.

**13. Recursively sum nested numbers**

```jq
def recursive_sum:
  if type == "number" then
    .
  elif type == "array" then
    map(recursive_sum) | add
  elif type == "object" then
    [.[] | recursive_sum] | add
  else
    0
  end;

recursive_sum
```

**14. Generate a slug**

```jq
def slugify:
  ascii_downcase
  | gsub("[^a-z0-9]+"; "-")
  | gsub("(^-+|-+$)"; "");

"Hello jq Functions" | slugify
```

Output:

```json
"hello-jq-functions"
```

**15. Create and import a reusable library**

Create `user_utils.jq`:

```jq
def full_name:
  "\(.first_name) \(.last_name)";

def is_active:
  .active == true;

def public_profile:
  {
    name: full_name,
    active: is_active
  };
```

Create `main.jq`:

```jq
include "user_utils";

.users
| map(public_profile)
```

Run:

```bash
jq -L . -f main.jq users.json
```
