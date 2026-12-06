# GNU Make Conditional Rules

Conditional rules allow GNU Make to include, exclude, or modify parts of a Makefile based on variable values and configuration settings.

They are useful when a project supports multiple build modes, operating systems, compilers, architectures, optional features, and development environments.

GNU Make provides conditional directives such as `ifeq`, `ifneq`, `ifdef`, and `ifndef`.

# 🗁 What Are Conditional Directives?

Conditional directives control which parts of a Makefile are parsed.

For example:

```makefile
DEBUG := yes

ifeq ($(DEBUG),yes)
CFLAGS := -g -O0
else
CFLAGS := -O2
endif
```

When `DEBUG` is `yes`, GNU Make selects the first branch. Otherwise, it selects the `else` branch.

Conditional directives are evaluated while Make reads the Makefile, not while recipes execute.

# 🗁 Conditional Processing Flow

```mermaid
flowchart TD
    A["Read Makefile"] --> B["Encounter conditional directive"]
    B --> C["Evaluate condition"]
    C --> D{"Condition true?"}
    D -->|Yes| E["Parse first branch"]
    D -->|No| F["Parse alternative branch"]
    E --> G["Continue reading Makefile"]
    F --> G
    G --> H["Build dependency graph"]
    H --> I["Execute selected recipes"]
```

# 🗁 ifeq

The `ifeq` directive compares two values.

Syntax:

```makefile
ifeq (arg1,arg2)
    statements
endif
```

An alternative syntax uses whitespace separation:

```makefile
ifeq arg1 arg2
    statements
endif
```

Example:

```makefile
BUILD_MODE := debug

ifeq ($(BUILD_MODE),debug)
CFLAGS := -g -O0
endif
```

If both expanded values are equal, the statements inside the conditional are parsed.

Example with an alternative branch:

```makefile
BUILD_MODE := release

ifeq ($(BUILD_MODE),debug)
CFLAGS := -g -O0
else
CFLAGS := -O2
endif
```

Result:

```text
CFLAGS = -O2
```

# 🗁 ifneq

The `ifneq` directive checks whether two values are different.

Syntax:

```makefile
ifneq (arg1,arg2)
    statements
endif
```

Example:

```makefile
COMPILER := gcc

ifneq ($(COMPILER),clang)
CC := gcc
else
CC := clang
endif
```

The `ifneq` branch is selected when the expanded arguments are not equal.

# 🗁 ifdef

The `ifdef` directive checks whether a variable has a nonempty value.

Syntax:

```makefile
ifdef VARIABLE
    statements
endif
```

Example:

```makefile
DEBUG := yes

ifdef DEBUG
CFLAGS := -g -O0
endif
```

The conditional is true because `DEBUG` has a nonempty value.

An important distinction: `ifdef` checks the variable's defined value, not whether the variable was explicitly declared in the Makefile.

For example:

```makefile
DEBUG :=

ifdef DEBUG
$(info Debug enabled)
else
$(info Debug disabled)
endif
```

Output:

```text
Debug disabled
```

For a variable defined as:

```makefile
DEBUG = $(EMPTY)
EMPTY :=
```

`ifdef DEBUG` is false because the expanded value of `DEBUG` is empty.

# 🗁 ifndef

The `ifndef` directive checks whether a variable has an empty value or is undefined.

Syntax:

```makefile
ifndef VARIABLE
    statements
endif
```

Example:

```makefile
ifndef CC
CC := gcc
endif
```

This supplies a default compiler when `CC` is empty or undefined.

GNU Make already provides a built-in default for `CC` in many configurations, so this pattern is most useful for project-specific variables.

# 🗁 else

The `else` directive provides an alternative branch.

Example:

```makefile
OS := Linux

ifeq ($(OS),Linux)
PLATFORM := linux
else
PLATFORM := other
endif
```

Only the selected branch is parsed.

# 🗁 endif

Every conditional directive must be closed with `endif`.

Example:

```makefile
ifeq ($(BUILD_MODE),debug)
CFLAGS := -g
endif
```

Nested conditionals require a corresponding `endif` for each opening directive.

# 🗁 Nested Conditionals

Conditional directives can be nested to represent more complex configuration logic.

Example:

```makefile
OS := Linux
BUILD_MODE := debug

ifeq ($(OS),Linux)
    ifeq ($(BUILD_MODE),debug)
        CFLAGS := -g -O0
    else
        CFLAGS := -O2
    endif
else
    CFLAGS := -O2
endif
```

This selects compiler flags based on both the operating system and build mode.

A nested conditional should be structured clearly to make its logic easy to maintain.

# 🗁 Multiple Conditional Branches

GNU Make does not provide an `elseif` directive. However, nested conditionals can implement equivalent behavior.

Example:

```makefile
BUILD_MODE := release

ifeq ($(BUILD_MODE),debug)
CFLAGS := -g -O0
else
    ifeq ($(BUILD_MODE),release)
        CFLAGS := -O2
    else
        ifeq ($(BUILD_MODE),profile)
            CFLAGS := -pg -O2
        else
            $(error Unsupported BUILD_MODE: $(BUILD_MODE))
        endif
    endif
endif
```

This supports three build modes:

* `debug`
* `release`
* `profile`

Any unsupported value produces an error.

# 🗁 Conditional Variable Assignment

Conditionals are frequently used to assign values depending on configuration.

Example:

```makefile
BUILD_MODE ?= release

ifeq ($(BUILD_MODE),debug)
CFLAGS := -g -O0 -Wall -Wextra
else
CFLAGS := -O2 -Wall -Wextra
endif
```

The `?=` assignment supplies a default only when the variable is undefined.

This example supports command-line configuration:

```bash
make BUILD_MODE=debug
```

Or:

```bash
make BUILD_MODE=release
```

The selected mode determines the compiler flags.

# 🗁 Conditional Compilation Flags

A project may need different compiler options for debug and release builds.

```makefile
CC := gcc
BUILD_MODE ?= release

COMMON_FLAGS := -Wall -Wextra

ifeq ($(BUILD_MODE),debug)
CFLAGS := $(COMMON_FLAGS) -g -O0
else ifeq ($(BUILD_MODE),release)
CFLAGS := $(COMMON_FLAGS) -O2 -DNDEBUG
else
$(error Invalid BUILD_MODE: $(BUILD_MODE))
endif
```

GNU Make supports `else ifeq` as a compact conditional form.

The example above is equivalent to nested `else` and `ifeq` directives.

Build in debug mode:

```bash
make BUILD_MODE=debug
```

Build in release mode:

```bash
make BUILD_MODE=release
```

# 🗁 Conditional Operating System Configuration

A Makefile can select platform-specific settings.

GNU Make provides the built-in variable `$(OS)` on Windows versions of GNU Make that define it. On Unix-like systems, it is commonly undefined.

A more portable approach for GNU Make is to use the `uname` command on systems where that command is available.

Example:

```makefile
UNAME_S := $(shell uname -s)

ifeq ($(UNAME_S),Linux)
PLATFORM := linux
CFLAGS += -DLINUX
else ifeq ($(UNAME_S),Darwin)
PLATFORM := macos
CFLAGS += -DMACOS
else
PLATFORM := unknown
endif
```

This example assumes a Unix-like environment with `uname`.

For native Windows builds, use an appropriate platform-detection mechanism rather than assuming `uname` is installed.

# 🗁 Conditional Compiler Selection

A project may support different compilers.

```makefile
COMPILER ?= gcc

ifeq ($(COMPILER),gcc)
CC := gcc
CFLAGS += -Wall -Wextra
else ifeq ($(COMPILER),clang)
CC := clang
CFLAGS += -Wall -Wextra
else
$(error Unsupported compiler: $(COMPILER))
endif
```

Usage:

```bash
make COMPILER=gcc
```

Or:

```bash
make COMPILER=clang
```

This allows the same project to build with different supported compilers.

# 🗁 Conditional Feature Configuration

Conditional directives can enable or disable optional project features.

```makefile
ENABLE_LOGGING ?= yes
ENABLE_CACHE ?= no

ifeq ($(ENABLE_LOGGING),yes)
CFLAGS += -DENABLE_LOGGING
endif

ifeq ($(ENABLE_CACHE),yes)
CFLAGS += -DENABLE_CACHE
endif
```

Build with logging:

```bash
make ENABLE_LOGGING=yes
```

Build with caching:

```bash
make ENABLE_CACHE=yes
```

Feature flags can also control source files:

```makefile
SOURCES := $(wildcard src/*.c)

ifeq ($(ENABLE_CACHE),no)
SOURCES := $(filter-out src/cache.c,$(SOURCES))
endif
```

This excludes the cache implementation when caching is disabled.

# 🗁 Conditional Include Directives

GNU Make supports conditional inclusion of Makefiles.

The `include` directive reads another Makefile:

```makefile
include config.mk
```

You can make an included file optional with `-include`:

```makefile
-include local.mk
```

The leading hyphen tells Make to ignore errors when the file cannot be read.

Another form is:

```makefile
sinclude local.mk
```

This has the same behavior as `-include`.

Conditional directives can determine which configuration file is included:

```makefile
BUILD_MODE ?= release

ifeq ($(BUILD_MODE),debug)
include config/debug.mk
else
include config/release.mk
endif
```

This is useful for separating environment-specific settings from the main Makefile.

# 🗁 Conditional Rule Definitions

A conditional can determine which rules are defined.

Example:

```makefile
BUILD_MODE ?= release

ifeq ($(BUILD_MODE),debug)

debug-info:
 @echo "Debug build selected"

else

debug-info:
 @echo "Release build selected"

endif
```

Only one definition is parsed.

This technique is useful when different environments require different build targets or recipes.

# 🗁 Conditional Prerequisites

Conditionals can select prerequisites for a target.

Example:

```makefile
ENABLE_TESTS ?= no

.PHONY: all test

all: app

ifeq ($(ENABLE_TESTS),yes)
all: test
endif

app:
 @echo "Building application"

test:
 @echo "Running tests"
```

When tests are enabled:

```bash
make ENABLE_TESTS=yes
```

The `all` target depends on both `app` and `test`.

When tests are disabled:

```bash
make ENABLE_TESTS=no
```

The `all` target depends only on `app`.

# 🗁 Conditional Rules vs Conditional Functions

GNU Make provides both conditional directives and the `if` function, but they operate differently.

| Feature | Conditional directives | `if` function |
|---|---|---|
| Syntax | `ifeq`, `ifdef`, etc. | `$(if ...)` |
| Evaluation | While reading Makefile | During expansion |
| Controls parsing | Yes | No |
| Selects text | Yes | Yes |
| Suitable for rules | Yes | Indirectly |
| Lazy branch expansion | Not applicable in the same way | Yes |

Directive example:

```makefile
ifeq ($(DEBUG),yes)
CFLAGS := -g
else
CFLAGS := -O2
endif
```

Function example:

```makefile
CFLAGS := $(if $(filter yes,$(DEBUG)),-g,-O2)
```

Use directives when entire sections of a Makefile need to be included or excluded.

Use the `if` function when selecting a value during variable expansion.

# 🗁 Conditional Directives and Whitespace

GNU Make ignores leading whitespace before conditional directives in normal Makefile syntax, but directives must not be written as recipe commands.

Correct:

```makefile
ifeq ($(DEBUG),yes)
CFLAGS := -g
endif
```

Incorrect:

```makefile
target:
 ifeq ($(DEBUG),yes)
  echo "Debug enabled"
 endif
```

Recipes are passed to the shell. Make conditional directives are interpreted by Make itself.

To execute shell conditions, use shell syntax:

```makefile
check:
 if [ "$(DEBUG)" = "yes" ]; then \
  echo "Debug enabled"; \
 else \
  echo "Debug disabled"; \
 fi
```

# 🗁 Practical Example: Complete Multi-Mode Makefile

Consider a small C project:

```text
project/
├── Makefile
├── include/
│   └── app.h
├── src/
│   ├── main.c
│   ├── auth.c
│   └── cache.c
└── build/
```

Create the following Makefile:

```makefile
CC ?= gcc

BUILD_MODE ?= release
ENABLE_CACHE ?= yes

SRC_DIR := src
BUILD_DIR := build
TARGET := $(BUILD_DIR)/app

COMMON_FLAGS := -Wall -Wextra -Iinclude

ifeq ($(BUILD_MODE),debug)
CFLAGS := $(COMMON_FLAGS) -g -O0
else ifeq ($(BUILD_MODE),release)
CFLAGS := $(COMMON_FLAGS) -O2 -DNDEBUG
else
$(error Unsupported BUILD_MODE: $(BUILD_MODE))
endif

SOURCES := $(wildcard $(SRC_DIR)/*.c)

ifeq ($(ENABLE_CACHE),no)
SOURCES := $(filter-out $(SRC_DIR)/cache.c,$(SOURCES))
endif

OBJECTS := $(patsubst $(SRC_DIR)/%.c,$(BUILD_DIR)/%.o,$(SOURCES))

.PHONY: all clean info

all: $(TARGET)

$(TARGET): $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

$(BUILD_DIR)/%.o: $(SRC_DIR)/%.c
 mkdir -p $(BUILD_DIR)
 $(CC) $(CFLAGS) -c $< -o $@

info:
 @echo "Build mode: $(BUILD_MODE)"
 @echo "Cache enabled: $(ENABLE_CACHE)"
 @echo "Sources: $(SOURCES)"
 @echo "Objects: $(OBJECTS)"

clean:
 rm -rf $(BUILD_DIR)
```

Build the default configuration:

```bash
make
```

Build in debug mode:

```bash
make BUILD_MODE=debug
```

Disable caching:

```bash
make ENABLE_CACHE=no
```

Inspect the selected configuration:

```bash
make info BUILD_MODE=debug ENABLE_CACHE=no
```

Clean generated files:

```bash
make clean
```

# 🗁 Debugging Conditional Logic

When a conditional selects an unexpected branch, inspect the variables involved.

Print values:

```makefile
$(info BUILD_MODE = '$(BUILD_MODE)')
$(info DEBUG = '$(DEBUG)')
```

Check whether a variable is defined:

```makefile
$(info DEBUG origin: $(origin DEBUG))
```

Inspect its expansion type:

```makefile
$(info DEBUG flavor: $(flavor DEBUG))
```

Use a conditional diagnostic:

```makefile
ifdef DEBUG
$(info DEBUG is nonempty)
else
$(info DEBUG is empty or undefined)
endif
```

Run Make with debug information:

```bash
make --debug=v
```

Inspect the Make database:

```bash
make -pn
```

These techniques help identify unexpected variable values, command-line overrides, and configuration conflicts.

# 🗁 Common Mistakes

**Using `ifdef` to test for a specific value**

Incorrect:

```makefile
DEBUG := no

ifdef DEBUG
CFLAGS := -g
endif
```

This branch is selected because `DEBUG` is nonempty, even though its value is `no`.

Correct:

```makefile
ifeq ($(DEBUG),yes)
CFLAGS := -g
endif
```

**Confusing empty and undefined variables**

An empty variable and an undefined variable can behave similarly in conditionals, but their origins are different.

```makefile
EMPTY :=
```

Inspect the difference:

```makefile
$(info EMPTY origin: $(origin EMPTY))
$(info MISSING origin: $(origin MISSING))
```

**Forgetting `endif`**

Every conditional directive must be closed.

Incorrect:

```makefile
ifeq ($(DEBUG),yes)
CFLAGS := -g
```

Correct:

```makefile
ifeq ($(DEBUG),yes)
CFLAGS := -g
endif
```

**Using Make conditionals inside recipes**

Make conditionals must be placed in Makefile syntax, not inside shell recipe commands.

Use shell `if` statements when the condition must be evaluated during recipe execution.

**Comparing values with unexpected whitespace**

Values may contain leading or trailing whitespace.

Use `strip` when whitespace normalization is necessary:

```makefile
ifeq ($(strip $(BUILD_MODE)),debug)
CFLAGS := -g
endif
```

**Assuming command-line variables are always replaceable**

Command-line variable assignments generally override ordinary Makefile assignments.

For example:

```makefile
BUILD_MODE := release
```

Running:

```bash
make BUILD_MODE=debug
```

normally selects `debug`.

Use `override` only when the Makefile must intentionally replace a command-line assignment.

**Using unsupported conditional syntax**

GNU Make supports `else ifeq` and `else ifneq` as nested conditional forms. These are GNU Make features and should not be assumed to work identically in every other Make implementation.

# 🗁 Best Practices

* Use `?=` to define configurable defaults.
* Use `ifeq` and `ifneq` for explicit value comparisons.
* Use `ifdef` and `ifndef` when testing whether a variable expands to a nonempty value.
* Keep nested conditional blocks shallow and readable.
* Validate unsupported configuration values with `$(error ...)`.
* Separate environment-specific configuration into included Makefiles.
* Use conditional prerequisites for optional build stages.
* Prefer Make conditionals for Makefile configuration and shell conditions for runtime recipe logic.
* Document supported configuration values.
* Test every supported build mode independently.
* Avoid relying on environment-specific commands for platform detection without checking their availability.

# 🗁 Practice Exercises

**Exercise 1: Debug configuration**

Create a conditional that assigns `-g -O0` when `DEBUG=yes` and `-O2` otherwise.

**Exercise 2: Compiler selection**

Support `gcc` and `clang` through a `COMPILER` variable. Print an error for unsupported compilers.

**Exercise 3: Operating system detection**

Use `uname -s` to identify Linux and macOS and assign different platform flags.

**Exercise 4: Optional tests**

Create an `all` target that depends on `test` only when `ENABLE_TESTS=yes`.

**Exercise 5: Optional feature**

Create a conditional that adds `-DENABLE_CACHE` when caching is enabled.

**Exercise 6: Multiple build modes**

Support `debug`, `release`, and `profile` configurations using conditional branches.

**Exercise 7: Configuration includes**

Create separate configuration files for debug and release builds and include the appropriate file based on `BUILD_MODE`.

**Exercise 8: Variable inspection**

Use `origin` and `flavor` to inspect a variable supplied from the command line and one defined in the Makefile.

**Exercise 9: Empty variable checking**

Use `ifdef`, `ifndef`, and `ifeq` to compare the behavior of an undefined variable, an empty variable, and a nonempty variable.

**Exercise 10: Complete build configuration**

Extend the practical Makefile to support:

* Debug and release modes.
* Optional caching.
* Optional tests.
* Compiler selection.
* An informational configuration target.

# 🗁 Quick Reference

| Directive | Purpose |
|---|---|
| `ifeq` | Execute a section when two values are equal |
| `ifneq` | Execute a section when two values differ |
| `ifdef` | Execute a section when a variable expands to a nonempty value |
| `ifndef` | Execute a section when a variable expands to an empty value |
| `else` | Provide an alternative conditional branch |
| `endif` | Close a conditional block |
| `include` | Include another Makefile |
| `-include` | Include a Makefile while ignoring missing-file errors |
| `sinclude` | Alternative form of `-include` |
| `$(if ...)` | Select an expansion result conditionally |
| `$(error ...)` | Stop processing with an error |
| `$(warning ...)` | Print a warning |
| `$(info ...)` | Print an informational message |

Conditional rules make Makefiles adaptable to different development and production environments. By combining conditional directives with variables, functions, and prerequisite lists, you can build configurable systems while keeping the core build logic reusable and maintainable.
