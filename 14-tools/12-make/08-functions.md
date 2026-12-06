# GNU Make Functions

GNU Make provides a collection of built-in functions for manipulating text, filenames, variables, lists, and shell command output. Functions make Makefiles more dynamic, reusable, and maintainable.

They are especially useful when automatically discovering source files, generating object file lists, filtering dependencies, constructing paths, and creating reusable build rules.

# 🗁 What Are Make Functions?

A Make function accepts arguments, performs an operation, and returns a result during Makefile expansion.

The general syntax is:

```makefile
$(function arguments)
```

You can also use braces:

```makefile
${function arguments}
```

For example:

```makefile
FILES := main.c app.c utils.c

SOURCES := $(sort $(FILES))
```

The `sort` function sorts the words in its argument and removes duplicates.

Function calls can be nested:

```makefile
SOURCES := $(wildcard src/*.c)
OBJECTS := $(patsubst src/%.c,build/%.o,$(SOURCES))
```

# 🗁 How Function Expansion Works

GNU Make expands functions when it evaluates the surrounding variable or expression.

```mermaid
flowchart TD
    A["Makefile expression"] --> B["Function invocation"]
    B --> C["Expand function arguments"]
    C --> D["Execute function"]
    D --> E["Return text result"]
    E --> F["Continue Makefile expansion"]
```

Consider:

```makefile
FILES := main.c app.c utils.c
COUNT := $(words $(FILES))

$(info Source count: $(COUNT))
```

Output:

```text
Source count: 3
```

# 🗁 Function Arguments and Whitespace

Function arguments are generally separated by commas.

```makefile
$(function argument1,argument2,argument3)
```

Whitespace immediately following the opening parenthesis is generally part of the first argument. Trailing whitespace before a comma can also become part of an argument.

For example:

```makefile
FILES := main.c app.c utils.c

RESULT := $(filter %.c,$(FILES))
```

The `filter` function receives two arguments:

* Pattern: `%.c`
* Text: `$(FILES)`

Be careful when passing literal commas or parentheses because Make uses them to identify function argument boundaries.

For complex expressions, store values in variables or use helper variables to simplify nested calls.

# 🗁 Text Functions

Text functions manipulate whitespace-separated words and strings.

# 🗁 subst

Replaces every occurrence of a substring with another substring.

Syntax:

```makefile
$(subst from,to,text)
```

Example:

```makefile
FILES := main.c app.c utils.c

OBJECTS := $(subst .c,.o,$(FILES))

$(info $(OBJECTS))
```

Output:

```text
main.o app.o utils.o
```

Unlike `patsubst`, `subst` performs literal substring replacement.

# 🗁 patsubst

Replaces words matching a pattern.

Syntax:

```makefile
$(patsubst pattern,replacement,text)
```

The `%` character represents a wildcard portion of a word.

Example:

```makefile
SOURCES := main.c app.c utils.c

OBJECTS := $(patsubst %.c,%.o,$(SOURCES))
```

Result:

```text
main.o app.o utils.o
```

A more practical example:

```makefile
SOURCES := src/main.c src/app.c src/utils.c

OBJECTS := $(patsubst src/%.c,build/%.o,$(SOURCES))
```

Result:

```text
build/main.o build/app.o build/utils.o
```

A shorthand form is available when the pattern ends in `%` and the replacement ends in `%`:

```makefile
$(VAR:pattern=replacement)
```

For example:

```makefile
OBJECTS := $(SOURCES:%.c=%.o)
```

# 🗁 strip

Removes leading and trailing whitespace and reduces consecutive internal whitespace to a single space.

Syntax:

```makefile
$(strip text)
```

Example:

```makefile
FILES :=    main.c      app.c       utils.c

CLEAN_FILES := $(strip $(FILES))
```

Result:

```text
main.c app.c utils.c
```

This is useful when constructing lists from multiple variables.

```makefile
SOURCES := $(strip $(CORE_SOURCES) $(EXTRA_SOURCES))
```

# 🗁 findstring

Searches for a literal substring inside another string.

Syntax:

```makefile
$(findstring find,text)
```

It returns the search string if found; otherwise, it returns an empty string.

Example:

```makefile
TEXT := development build environment

RESULT := $(findstring build,$(TEXT))
```

The result is:

```text
build
```

Example with a condition:

```makefile
ifneq ($(findstring release,$(BUILD_MODE)),)
$(info Release build selected)
endif
```

For checking whether a word matches a pattern, use `filter` instead.

# 🗁 filter

Returns words matching one or more patterns.

Syntax:

```makefile
$(filter pattern...,text)
```

Example:

```makefile
FILES := main.c app.cpp styles.css utils.c

C_FILES := $(filter %.c,$(FILES))
```

Result:

```text
main.c utils.c
```

Multiple patterns are supported:

```makefile
SOURCE_FILES := $(filter %.c %.cpp,$(FILES))
```

Result:

```text
main.c app.cpp utils.c
```

# 🗁 filter-out

Returns words that do not match the supplied patterns.

Syntax:

```makefile
$(filter-out pattern...,text)
```

Example:

```makefile
FILES := main.c app.c test.c README.md

PRODUCTION_FILES := $(filter-out test.c,$(FILES))
```

Result:

```text
main.c app.c README.md
```

You can exclude multiple patterns:

```makefile
SOURCES := main.c test.c debug.c app.c

PRODUCTION_SOURCES := $(filter-out test.c debug.c,$(SOURCES))
```

# 🗁 sort

Sorts words alphabetically and removes duplicates.

Syntax:

```makefile
$(sort list)
```

Example:

```makefile
FILES := utils.c main.c app.c main.c

SORTED := $(sort $(FILES))
```

Result:

```text
app.c main.c utils.c
```

The function is useful for creating predictable lists and removing duplicate entries.

Note that sorting changes the original order. Do not use it when source-file ordering is significant.

# 🗁 word

Returns a specific word from a list.

Syntax:

```makefile
$(word n,text)
```

Word positions start at `1`.

Example:

```makefile
FILES := main.c app.c utils.c

FIRST := $(word 1,$(FILES))
SECOND := $(word 2,$(FILES))
```

Results:

```text
FIRST = main.c
SECOND = app.c
```

An out-of-range position returns an empty string.

# 🗁 wordlist

Returns a range of words from a list.

Syntax:

```makefile
$(wordlist s,e,text)
```

The starting and ending positions are inclusive.

Example:

```makefile
FILES := main.c app.c utils.c database.c logger.c

SELECTED := $(wordlist 2,4,$(FILES))
```

Result:

```text
app.c utils.c database.c
```

# 🗁 words

Counts the number of whitespace-separated words.

Syntax:

```makefile
$(words text)
```

Example:

```makefile
SOURCES := main.c app.c utils.c database.c

SOURCE_COUNT := $(words $(SOURCES))
```

Result:

```text
4
```

Example using the result:

```makefile
$(info Total source files: $(words $(SOURCES)))
```

# 🗁 firstword

Returns the first word in a list.

Syntax:

```makefile
$(firstword names...)
```

Example:

```makefile
FILES := main.c app.c utils.c

FIRST_FILE := $(firstword $(FILES))
```

Result:

```text
main.c
```

# 🗁 lastword

Returns the last word in a list.

Syntax:

```makefile
$(lastword names...)
```

Example:

```makefile
FILES := main.c app.c utils.c

LAST_FILE := $(lastword $(FILES))
```

Result:

```text
utils.c
```

# 🗁 Filename Functions

Filename functions manipulate file paths, directory names, extensions, and lists of filenames.

# 🗁 dir

Extracts the directory portion of each filename.

Syntax:

```makefile
$(dir names...)
```

Example:

```makefile
FILES := src/main.c src/utils/helper.c app.c

DIRECTORIES := $(dir $(FILES))
```

Result:

```text
src/ src/utils/ ./
```

A filename without a directory component produces `./`.

# 🗁 notdir

Removes directory components and returns filenames.

Syntax:

```makefile
$(notdir names...)
```

Example:

```makefile
FILES := src/main.c src/utils/helper.c app.c

NAMES := $(notdir $(FILES))
```

Result:

```text
main.c helper.c app.c
```

Be aware that files in different directories can have the same basename.

For example:

```makefile
FILES := src/main.c tests/main.c
```

Applying `notdir` produces:

```text
main.c main.c
```

This loses directory information and may create naming conflicts.

# 🗁 suffix

Extracts the final suffix of each filename.

Syntax:

```makefile
$(suffix names...)
```

Example:

```makefile
FILES := main.c app.cpp styles.css archive.tar.gz README

EXTENSIONS := $(suffix $(FILES))
```

Result:

```text
.c .cpp .css .gz
```

A filename without a suffix contributes an empty word.

For `archive.tar.gz`, the suffix is `.gz`, not `.tar.gz`.

# 🗁 basename

Removes the final suffix from each filename.

Syntax:

```makefile
$(basename names...)
```

Example:

```makefile
FILES := src/main.c src/app.cpp archive.tar.gz README

NAMES := $(basename $(FILES))
```

Result:

```text
src/main src/app archive.tar README
```

# 🗁 addsuffix

Appends a suffix to every word in a list.

Syntax:

```makefile
$(addsuffix suffix,names...)
```

Example:

```makefile
MODULES := main app utils

OBJECTS := $(addsuffix .o,$(MODULES))
```

Result:

```text
main.o app.o utils.o
```

# 🗁 addprefix

Adds a prefix to every word in a list.

Syntax:

```makefile
$(addprefix prefix,names...)
```

Example:

```makefile
FILES := main.c app.c utils.c

OBJECTS := $(addprefix build/,$(FILES:.c=.o))
```

Result:

```text
build/main.o build/app.o build/utils.o
```

# 🗁 join

Joins corresponding words from two lists.

Syntax:

```makefile
$(join list1,list2)
```

Example:

```makefile
DIRECTORIES := src/ tests/
NAMES := main.c test.c

FILES := $(join $(DIRECTORIES),$(NAMES))
```

Result:

```text
src/main.c tests/test.c
```

If the lists have different lengths, unmatched words are appended unchanged.

Example:

```makefile
A := src/ tests/ docs/
B := main.c test.c

RESULT := $(join $(A),$(B))
```

Result:

```text
src/main.c tests/test.c docs/
```

# 🗁 wildcard

Finds existing filesystem entries matching one or more wildcard patterns.

Syntax:

```makefile
$(wildcard pattern...)
```

Example:

```makefile
SOURCES := $(wildcard src/*.c)
```

This returns the matching `.c` files inside `src/`.

Multiple patterns can be supplied:

```makefile
SOURCES := $(wildcard src/*.c src/*.cpp)
```

Unlike ordinary shell glob expansion, `wildcard` is a Make function that evaluates filesystem patterns during Makefile expansion.

If no files match a pattern, that pattern contributes an empty result.

For recursive source discovery, use explicit patterns for the directory levels you need:

```makefile
SOURCES := $(wildcard src/*.c src/*/*.c src/*/*/*.c)
```

This is not an unlimited recursive search.

# 🗁 realpath

Resolves a path into its canonical absolute path.

Syntax:

```makefile
$(realpath names...)
```

It resolves symbolic links and normalizes the path.

Example:

```makefile
PROJECT_DIR := $(realpath .)
```

`realpath` requires the referenced path to exist. Nonexistent paths produce an empty result.

# 🗁 abspath

Converts paths into absolute paths and normalizes path components.

Syntax:

```makefile
$(abspath names...)
```

Example:

```makefile
PROJECT_DIR := $(abspath .)
SOURCE_DIR := $(abspath src/../src)
```

Unlike `realpath`, `abspath` does not resolve symbolic links and does not require the target to exist.

# 🗁 realpath vs abspath

| Feature | `realpath` | `abspath` |
|---|---|---|
| Produces absolute paths | Yes | Yes |
| Removes `.` and `..` | Yes | Yes |
| Resolves symbolic links | Yes | No |
| Requires existing paths | Yes | No |
| Canonicalizes filesystem paths | Yes | No |

Choose `abspath` when you need a normalized absolute path for a path that may not exist yet.

Choose `realpath` when you need to resolve an existing filesystem path and its symbolic links.

# 🗁 Conditional Functions

Conditional functions select or combine values during expansion.

# 🗁 if

Evaluates a condition and returns one of two alternatives.

Syntax:

```makefile
$(if condition,then-part,else-part)
```

The `else-part` is optional.

The condition is considered true if its expanded value is nonempty.

Example:

```makefile
DEBUG := yes

CFLAGS := $(if $(filter yes,$(DEBUG)),-g -O0,-O2)
```

When `DEBUG` is `yes`, the result is:

```text
-g -O0
```

When `DEBUG` is empty or does not match `yes`, the result is:

```text
-O2
```

The `then-part` and `else-part` are expanded lazily: only the selected branch is expanded.

This is useful for avoiding unnecessary or invalid expansions.

# 🗁 or

Returns the first nonempty argument after expansion.

Syntax:

```makefile
$(or condition1,condition2,...)
```

Example:

```makefile
CC :=

COMPILER := $(or $(CC),gcc)
```

Result:

```text
gcc
```

Another example:

```makefile
MODE := $(or $(BUILD_MODE),$(DEFAULT_MODE),development)
```

The first nonempty value is returned.

# 🗁 and

Returns an empty string if any argument is empty; otherwise, it returns the last argument.

Syntax:

```makefile
$(and condition1,condition2,...)
```

Example:

```makefile
A := enabled
B := configured

RESULT := $(and $(A),$(B))
```

Result:

```text
configured
```

If either variable is empty, the result is empty.

# 🗁 intcmp

Compares integer values and selects a result based on their relationship.

Syntax in GNU Make 4.4 and later:

```makefile
$(intcmp lhs,rhs,lt-part,eq-part,gt-part)
```

The final three arguments are optional.

Example:

```makefile
VERSION := 5

RESULT := $(intcmp $(VERSION),4,older,equal,newer)
```

Result:

```text
newer
```

The function compares integer values and chooses the less-than, equal-to, or greater-than result.

Check the installed GNU Make version before using this function:

```bash
make --version
```

# 🗁 Variable and Expansion Functions

These functions inspect variables, control expansion, and construct reusable expressions.

# 🗁 value

Returns the unexpanded value of a variable.

Syntax:

```makefile
$(value variable)
```

Example:

```makefile
FILES = $(wildcard src/*.c)

EXPANDED := $(FILES)
RAW := $(value FILES)
```

`EXPANDED` receives the result of expanding `FILES`.

`RAW` receives the literal stored value:

```text
$(wildcard src/*.c)
```

This is useful when you need to inspect or preserve a variable's original definition.

# 🗁 origin

Identifies where a variable was defined.

Syntax:

```makefile
$(origin variable)
```

Possible results include:

| Result | Meaning |
|---|---|
| `undefined` | Variable has not been defined |
| `default` | Built-in Make variable |
| `environment` | Imported from the environment |
| `environment override` | Environment variable overriding a Make variable |
| `file` | Defined in a Makefile |
| `command line` | Supplied on the Make command line |
| `override` | Defined using the `override` directive |
| `automatic` | Automatic variable such as `$@` |

Example:

```makefile
$(info CC origin: $(origin CC))
```

This helps diagnose why a variable has a particular value.

# 🗁 flavor

Reports the type of variable definition.

Syntax:

```makefile
$(flavor variable)
```

Possible results:

* `undefined`
* `recursive`
* `simple`

Example:

```makefile
A = $(shell date)
B := $(shell date)

$(info A flavor: $(flavor A))
$(info B flavor: $(flavor B))
```

Output:

```text
A flavor: recursive
B flavor: simple
```

A recursive variable expands its value whenever referenced.

A simply expanded variable expands its value once when assigned.

# 🗁 foreach

Iterates over a list and evaluates an expression for each word.

Syntax:

```makefile
$(foreach var,list,text)
```

The variable named by `var` is temporarily assigned each word in the list while `text` is expanded.

Example:

```makefile
MODULES := auth users products

DIRECTORIES := $(foreach module,$(MODULES),src/$(module))
```

Result:

```text
src/auth src/users src/products
```

A more practical example:

```makefile
MODULES := auth users products

OBJECTS := $(foreach module,$(MODULES),build/$(module).o)
```

Result:

```text
build/auth.o build/users.o build/products.o
```

The temporary loop variable is local to the `foreach` expansion.

The result is a whitespace-separated list of the expanded expressions.

# 🗁 call

Invokes a parameterized user-defined variable.

Syntax:

```makefile
$(call variable,param1,param2,...)
```

Parameters are accessible through positional variables:

* `$(1)` — first argument
* `$(2)` — second argument
* `$(3)` — third argument
* `$(0)` — the variable name being called

Example:

```makefile
define make_object
build/$(1).o: src/$(1).c
 $(CC) $(CFLAGS) -c $$< -o $$@
endef

$(eval $(call make_object,main))
$(eval $(call make_object,utils))
```

This creates rules for:

```text
build/main.o
build/utils.o
```

The double dollar signs preserve automatic variables for the generated recipe.

# 🗁 let

Introduced in GNU Make 4.4, `let` provides temporary variable bindings while expanding an expression.

Syntax:

```makefile
$(let var1 var2 ...,list,text)
```

The words in `list` are assigned to the named variables in order. The remaining expression is then expanded with those temporary values.

Example:

```makefile
RESULT := $(let first second,main.c app.c,$(first) $(second))
```

Result:

```text
main.c app.c
```

This can make complicated expressions easier to read by assigning intermediate values local names.

The temporary bindings do not permanently modify the original variables.

Use `foreach` for repeated processing of list items. Use `let` when you need a small set of temporary named values.

# 🗁 eval

Expands its argument and parses the result as Makefile syntax.

Syntax:

```makefile
$(eval text)
```

It is commonly used to generate variables and rules dynamically.

Example:

```makefile
MODULES := auth users products

define module_rule
build/$(1).o: src/$(1).c
 $(CC) -c $$< -o $$@
endef

$(foreach module,$(MODULES),$(eval $(call module_rule,$(module))))
```

This generates one build rule per module.

The `eval` function performs two important stages:

1. Expands the supplied text.
2. Parses the expanded result as Makefile syntax, which can trigger further expansion.

This double-expansion behavior is a frequent source of errors.

Use `$$` when you need a dollar sign to survive the first expansion and reach the generated Makefile syntax.

# 🗁 file

Reads from or writes to files during Makefile expansion.

Available in GNU Make 4.0 and later.

Syntax:

```makefile
$(file operation filename[,text])
```

Supported operations include:

* `<` — read a file.
* `>` — write text to a file, replacing its contents.
* `>>` — append text to a file.

Example reading a file:

```makefile
CONFIG := $(file <config.txt)
```

Example writing a generated file:

```makefile
$(file >build-info.txt,Build started)
```

Example appending:

```makefile
$(file >>build-info.txt,Additional information)
```

The file function is useful for generating build metadata or reading configuration content, but file operations happen during Makefile expansion. Avoid placing unintended file writes in expressions that may expand repeatedly.

# 🗁 shell

Executes a shell command and captures its standard output.

Syntax:

```makefile
$(shell command)
```

Example:

```makefile
CURRENT_DATE := $(shell date +%Y-%m-%d)
```

Another example:

```makefile
GIT_COMMIT := $(shell git rev-parse --short HEAD)
```

The output is returned as Make text. Newlines are converted to spaces, and trailing newlines are removed.

A practical example:

```makefile
PROJECT_VERSION := $(shell cat VERSION)
```

Be careful when using `shell`:

* It starts an external shell command.
* It can slow down Makefile evaluation.
* It may execute repeatedly when used in recursively expanded variables.
* Its output can introduce unexpected whitespace.
* Its failure behavior should not be treated as a reliable error-handling mechanism by itself.

Prefer simply expanded variables when the command only needs to run once:

```makefile
BUILD_DATE := $(shell date +%Y-%m-%d)
```

Avoid unnecessary shell commands when a built-in Make function can perform the same operation.

# 🗁 guile

The `guile` function allows GNU Make to evaluate GNU Guile Scheme expressions when Make has been built with Guile support.

Syntax:

```makefile
$(guile scheme-expression)
```

Example:

```makefile
RESULT := $(guile (+ 10 20))
```

If GNU Make has the required Guile support, the result is:

```text
30
```

This function is specialized and is not normally required for everyday Makefiles.

# 🗁 Informational and Error Functions

GNU Make provides functions for printing diagnostic messages and stopping execution.

# 🗁 info

Prints an informational message during expansion.

Syntax:

```makefile
$(info message)
```

Example:

```makefile
SOURCES := main.c app.c utils.c

$(info Building sources: $(SOURCES))
```

Output:

```text
Building sources: main.c app.c utils.c
```

The function returns an empty string, so it can be used inside variable assignments without adding message text to the variable.

# 🗁 warning

Prints a warning message without immediately stopping Make.

Syntax:

```makefile
$(warning message)
```

Example:

```makefile
ifeq ($(CONFIG),)
$(warning CONFIG is not defined; using default configuration)
endif
```

Make continues after printing the warning.

# 🗁 error

Prints an error message and stops Makefile processing.

Syntax:

```makefile
$(error message)
```

Example:

```makefile
ifeq ($(CC),)
$(error C compiler is not configured)
endif
```

Use `error` when a required configuration or build dependency is missing.

# 🗁 Function Expansion Timing

Make functions are evaluated according to the expansion behavior of their surrounding expressions.

For example:

```makefile
FILES = $(wildcard src/*.c)
```

This is a recursively expanded variable. The wildcard expression is evaluated whenever `FILES` is expanded.

Compare:

```makefile
FILES := $(wildcard src/*.c)
```

This is a simply expanded variable. The wildcard expression is evaluated once when the assignment is parsed.

The distinction matters when files are created or removed during the build.

# 🗁 Practical Example

### 🖆 Practical Example: Automatic Source Discovery

Consider this project:

```text
project/
├── Makefile
├── include/
│   └── app.h
├── src/
│   ├── main.c
│   ├── auth.c
│   └── database.c
└── build/
```

A Makefile can discover source files and derive object filenames automatically.

```makefile
CC := gcc
CFLAGS := -Wall -Wextra -Iinclude

SRC_DIR := src
BUILD_DIR := build

SOURCES := $(wildcard $(SRC_DIR)/*.c)
OBJECTS := $(patsubst $(SRC_DIR)/%.c,$(BUILD_DIR)/%.o,$(SOURCES))

TARGET := $(BUILD_DIR)/app

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

$(BUILD_DIR)/%.o: $(SRC_DIR)/%.c
 mkdir -p $(BUILD_DIR)
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -rf $(BUILD_DIR)
```

Functions used:

| Function | Purpose |
|---|---|
| `wildcard` | Discovers source files |
| `patsubst` | Converts source paths into object paths |

Build:

```bash
make
```

Inspect discovered files:

```bash
make -pn | grep '^SOURCES'
```

Clean:

```bash
make clean
```

### 🖆 Practical Example: Filtering Source Files

Suppose a project contains production and test sources:

```makefile
ALL_SOURCES := main.c app.c auth.c test_main.c test_auth.c

TEST_SOURCES := $(filter test_%.c,$(ALL_SOURCES))
APP_SOURCES := $(filter-out test_%.c,$(ALL_SOURCES))

$(info Application sources: $(APP_SOURCES))
$(info Test sources: $(TEST_SOURCES))
```

Output:

```text
Application sources: main.c app.c auth.c
Test sources: test_main.c test_auth.c
```

This is useful when separate build targets require different source lists.

### 🖆 Practical Example: Building Module Paths with foreach

Suppose each module has its own source file:

```makefile
MODULES := auth users products reports

OBJECTS := $(foreach module,$(MODULES),build/$(module).o)

$(info Objects: $(OBJECTS))
```

Result:

```text
build/auth.o build/users.o build/products.o build/reports.o
```

This approach is useful when generating consistent paths from module names.

### 🖆 Practical Example: Reusable Rules with call and eval

A project may contain multiple independent modules.

```makefile
CC := gcc
CFLAGS := -Wall -Wextra -Iinclude

MODULES := auth users products

define compile_module
build/$(1).o: src/$(1).c
 mkdir -p build
 $(CC) $(CFLAGS) -c $$< -o $$@
endef

$(foreach module,$(MODULES),$(eval $(call compile_module,$(module))))

.PHONY: all

all: $(foreach module,$(MODULES),build/$(module).o)
```

This generates rules without manually writing one rule for every module.

Use this technique when a large project has many similar build targets. For small projects, ordinary pattern rules are usually simpler.

### 🖆 Practical Example: Version and Build Metadata

You can combine functions to generate build information.

```makefile
PROJECT_NAME := hands-on-notes
VERSION_FILE := VERSION

VERSION := $(strip $(file <$(VERSION_FILE)))
GIT_COMMIT := $(shell git rev-parse --short HEAD 2>/dev/null)
BUILD_DATE := $(shell date +%Y-%m-%d)

$(info Project: $(PROJECT_NAME))
$(info Version: $(VERSION))
$(info Commit: $(or $(GIT_COMMIT),unknown))
$(info Build date: $(BUILD_DATE))
```

This example assumes that `VERSION` exists. The Git command falls back to `unknown` if its output is empty.

### 🖆 Debugging Make Functions

When a function returns an unexpected result, inspect the input and output separately.

Use `info`:

```makefile
FILES := main.c app.c utils.c

$(info Original files: $(FILES))
$(info Object files: $(patsubst %.c,%.o,$(FILES)))
$(info File count: $(words $(FILES)))
```

Use `warning` for configuration diagnostics:

```makefile
ifeq ($(strip $(SOURCES)),)
$(warning No source files were discovered)
endif
```

Inspect variable origins:

```makefile
$(info CC value: $(CC))
$(info CC origin: $(origin CC))
$(info CC flavor: $(flavor CC))
```

Inspect the complete database of variables and rules:

```bash
make -pn
```

Check the Make version:

```bash
make --version
```

For debugging expansion, you can also use:

```makefile
$(info DEBUG: $(value SOURCES))
```

This displays the stored, unexpanded variable value.

# 🗁 Common Mistakes

**Using `subst` when `patsubst` is needed**

Incorrect when only file extensions should change:

```makefile
OBJECTS := $(subst .c,.o,$(FILES))
```

If a filename contains `.c` elsewhere, that occurrence is also replaced.

More precise:

```makefile
OBJECTS := $(patsubst %.c,%.o,$(FILES))
```

**Confusing `filter` and `filter-out`**

```makefile
C_FILES := $(filter %.c,$(FILES))
```

Returns matching files.

```makefile
NON_C_FILES := $(filter-out %.c,$(FILES))
```

Returns files that do not match.

**Assuming `wildcard` searches recursively**

```makefile
SOURCES := $(wildcard src/*.c)
```

Only matches files directly inside `src/`.

Use additional patterns or another deliberate file-discovery strategy for nested directories.

**Using `realpath` for nonexistent output directories**

```makefile
BUILD_DIR := $(realpath build)
```

If `build/` does not exist, the result may be empty.

Use:

```makefile
BUILD_DIR := $(abspath build)
```

when the directory will be created later.

**Using shell commands unnecessarily**

Avoid:

```makefile
SOURCES := $(shell find src -name '*.c')
```

when a simple pattern is sufficient:

```makefile
SOURCES := $(wildcard src/*.c)
```

**Forgetting double expansion in `eval`**

Incorrect:

```makefile
define object_rule
build/%.o: src/%.c
 $(CC) -c $< -o $@
endef
```

When this text is passed through `eval`, automatic variables may expand too early.

Correct:

```makefile
define object_rule
build/%.o: src/%.c
 $(CC) -c $$< -o $$@
endef
```

**Using unsupported function versions**

Functions such as `intcmp` and `let` require GNU Make 4.4 or later. The `file` function requires GNU Make 4.0 or later.

Check compatibility before using them in projects that run across different environments.

**Assuming Make functions are POSIX portable**

Many functions discussed here are GNU Make extensions. A Makefile intended for another implementation may require alternative syntax or a different build strategy.

# 🗁 Performance and Best Practices

* Prefer built-in Make functions over external shell commands when they can accomplish the same task.
* Use `:=` when a function should be evaluated only once.
* Use `wildcard` for straightforward source-file discovery.
* Use `patsubst` for pattern-based filename conversion.
* Use `filter` and `filter-out` to maintain separate source lists.
* Use `foreach` for straightforward list processing.
* Use `call` to reuse parameterized expressions.
* Use `eval` only when dynamic Makefile generation is genuinely useful.
* Avoid repeated expensive `shell` calls.
* Use `abspath` for normalized paths that may not exist yet.
* Use `realpath` when existing filesystem paths must be resolved.
* Keep nested expressions readable by splitting complicated operations into intermediate variables.
* Document GNU Make version requirements when using newer functions.
* Avoid sorting lists unless changing their order is acceptable.

# 🗁 Practice Exercises

**Exercise 1: Extension replacement**

Given:

```makefile
FILES := main.c app.c utils.c
```

Use `patsubst` to produce:

```text
main.o app.o utils.o
```

**Exercise 2: Source filtering**

Given:

```makefile
FILES := main.c app.cpp test.c styles.css
```

Use `filter` to select all C and C++ source files.

**Exercise 3: File counting**

Given:

```makefile
MODULES := auth users products reports
```

Use `words` to calculate the number of modules.

**Exercise 4: Directory extraction**

Given:

```makefile
FILES := src/main.c tests/test.c docs/guide.md
```

Use `dir` to extract their directories.

**Exercise 5: Automatic source discovery**

Write a Makefile expression that discovers all `.c` files directly inside `src/`.

**Exercise 6: Excluding test files**

Given:

```makefile
SOURCES := main.c app.c test_main.c test_auth.c
```

Use `filter-out` to exclude test files.

**Exercise 7: Module generation**

Given:

```makefile
MODULES := auth users products
```

Use `foreach` to generate:

```text
build/auth.o build/users.o build/products.o
```

**Exercise 8: Conditional compiler flags**

Use `if` to select `-O0` when `DEBUG` is enabled and `-O2` otherwise.

**Exercise 9: Reusable functions**

Create a parameterized Make variable with `define` and `call` that generates a source-to-object compilation rule.

**Exercise 10: Dynamic rule generation**

Use `foreach`, `call`, and `eval` to generate compilation rules for three modules.

# 🗁 Quick Reference

| Function | Purpose |
|---|---|
| `subst` | Replace literal substrings |
| `patsubst` | Replace words matching a pattern |
| `strip` | Normalize whitespace |
| `findstring` | Find a literal substring |
| `filter` | Select matching words |
| `filter-out` | Exclude matching words |
| `sort` | Sort and remove duplicates |
| `word` | Return a specific word |
| `wordlist` | Return a range of words |
| `words` | Count words |
| `firstword` | Return the first word |
| `lastword` | Return the last word |
| `dir` | Extract directory names |
| `notdir` | Remove directory components |
| `suffix` | Extract file suffixes |
| `basename` | Remove final file suffixes |
| `addsuffix` | Append suffixes |
| `addprefix` | Add prefixes |
| `join` | Join corresponding list elements |
| `wildcard` | Find matching filesystem entries |
| `realpath` | Resolve canonical existing paths |
| `abspath` | Normalize absolute paths |
| `if` | Select a conditional result |
| `or` | Return the first nonempty argument |
| `and` | Return empty if any argument is empty; otherwise return the last |
| `intcmp` | Compare integers |
| `value` | Retrieve an unexpanded variable value |
| `origin` | Identify variable origin |
| `flavor` | Identify variable expansion type |
| `foreach` | Iterate over a list |
| `call` | Invoke a parameterized variable |
| `let` | Create temporary variable bindings |
| `eval` | Generate and parse Makefile syntax |
| `file` | Read or write files |
| `shell` | Execute a shell command |
| `guile` | Evaluate GNU Guile expressions |
| `info` | Print informational messages |
| `warning` | Print warnings |
| `error` | Stop Makefile processing with an error |

GNU Make functions are powerful building blocks for dynamic Makefiles. Mastering text manipulation, filename processing, conditional expansion, and reusable rule generation makes it possible to maintain complex build systems without unnecessary shell scripting or duplicated rules.
