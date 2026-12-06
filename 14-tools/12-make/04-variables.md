# GNU Make Variables

Variables in GNU Make allow developers to store and reuse values throughout a Makefile.

They help centralize configuration, reduce repetition, and make build instructions easier to maintain.

Common uses include:

* Compiler commands.
* Compiler flags.
* Source file lists.
* Output directories.
* Build configurations.
* External tool commands.
* Project metadata.

Example:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra
TARGET := app

$(TARGET): main.c
 $(CC) $(CFLAGS) main.c -o $(TARGET)
```

Variables make it possible to change build configuration without modifying every recipe.

# 🗁 Variable References

GNU Make supports two common forms of variable references:

```makefile
$(VARIABLE)
${VARIABLE}
```

Example:

```makefile
APP_NAME := myapp

build:
 echo "Building $(APP_NAME)"
```

Both parentheses and braces are valid.

For consistency, `$(VARIABLE)` is commonly preferred.

# 🗁 Variable Assignment Operators

GNU Make provides several assignment operators. Their evaluation behavior differs.

# 🗁 Recursive Assignment (`=`)

The `=` operator creates a recursively expanded variable.

Its value is expanded when the variable is used, not when it is assigned.

```makefile
NAME = Application
MESSAGE = Building $(NAME)

NAME = Website

show:
 echo "$(MESSAGE)"
```

Output:

```text
Building Website
```

`MESSAGE` references the current value of `NAME` when `MESSAGE` is expanded.

This behavior is useful when a variable should reflect later changes to other variables.

# 🗁 Simple Assignment (`:=`)

The `:=` operator creates a simply expanded variable.

Its value is expanded immediately when the assignment is processed.

```makefile
NAME = Application
MESSAGE := Building $(NAME)

NAME = Website

show:
 echo "$(MESSAGE)"
```

Output:

```text
Building Application
```

The value of `NAME` was expanded when `MESSAGE` was assigned.

This operator is useful when you want to capture a value at a particular point in the Makefile.

# 🗁 Conditional Assignment (`?=`)

The `?=` operator assigns a value only if the variable is not already defined.

```makefile
CC ?= gcc
CFLAGS ?= -Wall -Wextra
```

If `CC` already has a value, GNU Make preserves it.

Example:

```makefile
CC ?= gcc

build:
 $(CC) main.c -o app
```

Override the compiler from the command line:

```bash
make CC=clang
```

Conditional assignment is useful for providing default configuration values.

# 🗁 Append Assignment (`+=`)

The `+=` operator appends text to an existing variable.

```makefile
CFLAGS := -Wall
CFLAGS += -Wextra
CFLAGS += -O2
```

The resulting value is:

```text
-Wall -Wextra -O2
```

Example:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra
CFLAGS += -O2

build:
 $(CC) $(CFLAGS) main.c -o app
```

The expansion behavior of `+=` depends on how the variable was originally defined:

* If the variable was defined using `:=`, the appended text is expanded immediately.
* If it was defined using `=`, the appended text is expanded when the variable is used.
* If it was previously undefined, `+=` behaves like a recursive assignment.

# 🗁 Override Assignment (`override`)

Normally, command-line variable assignments take precedence over ordinary Makefile assignments.

The `override` directive allows a Makefile assignment to take precedence over a command-line assignment.

```makefile
override CFLAGS := -Wall -Wextra -Werror

build:
 gcc $(CFLAGS) main.c -o app
```

Even if someone runs:

```bash
make CFLAGS=-O0
```

the Makefile's `override` assignment takes precedence.

Use this directive carefully because it restricts configuration flexibility.

# 🗁 Undefined Variables

An undefined variable normally expands to an empty string.

Example:

```makefile
build:
 echo "$(UNKNOWN_VARIABLE)"
```

The command effectively becomes:

```bash
echo ""
```

GNU Make does not automatically report an error for every undefined variable.

To help detect mistakes, use:

```bash
make --warn-undefined-variables
```

This option reports references to undefined variables in many situations.

# 🗁 Environment Variables

GNU Make imports environment variables from the shell environment.

Example:

```bash
export BUILD_MODE=production
make
```

Makefile:

```makefile
show:
 echo "Build mode: $(BUILD_MODE)"
```

Output:

```text
Build mode: production
```

By default, an ordinary Makefile assignment overrides an imported environment variable:

```makefile
BUILD_MODE := development
```

To preserve environment values when they are defined, use:

```makefile
BUILD_MODE ?= development
```

Run:

```bash
BUILD_MODE=production make show
```

# 🗁 Exporting Variables to Recipes

Variables defined in a Makefile are not automatically exported to every recipe's shell environment.

Use `export` to make a variable available to commands executed by recipes.

```makefile
export NODE_ENV := production

build:
 node build.js
```

You can also export a variable individually:

```makefile
APP_ENV := production
export APP_ENV
```

Or export selected variables:

```makefile
export APP_ENV DATABASE_HOST
```

To export all variables:

```makefile
.EXPORT_ALL_VARIABLES:
```

Exporting everything is generally unnecessary. Prefer exporting only variables required by external commands.

# 🗁 Unexporting Variables

Use `unexport` to prevent a variable from being passed through the environment to recipe commands.

```makefile
SECRET_TOKEN := example
unexport SECRET_TOKEN

show:
 env | grep SECRET_TOKEN
```

This controls environment propagation from Make to recipe processes.

It does not remove a variable from the Makefile's own variable database.

# 🗁 Automatic Variables

GNU Make provides automatic variables that are available inside recipes.

They describe the current target and its prerequisites.

| Variable | Meaning |
|---|---|
| `$@` | Name of the current target. |
| `$<` | First prerequisite. |
| `$^` | All prerequisites with duplicates removed. |
| `$+` | All prerequisites, including duplicates. |
| `$?` | Prerequisites newer than the target. |
| `$*` | Stem matched by an implicit or static pattern rule. |
| `$(@D)` | Directory portion of the target. |
| `$(@F)` | Filename portion of the target. |
| `$(<D)` | Directory portion of the first prerequisite. |
| `$(<F)` | Filename portion of the first prerequisite. |

Example:

```makefile
app: main.c utils.c
 gcc -o $@ $^
```

Equivalent command:

```bash
gcc -o app main.c utils.c
```

Automatic variables are especially useful in reusable build rules.

# 🗁 Variable Scope and Target-Specific Variables

GNU Make supports target-specific variables.

```makefile
debug: CFLAGS = -O0 -g
release: CFLAGS = -O2

debug:
 gcc $(CFLAGS) main.c -o app-debug

release:
 gcc $(CFLAGS) main.c -o app-release
```

The assignments apply when Make builds the associated targets.

Target-specific variables are also inherited by prerequisites when Make builds those prerequisites through the target.

If a prerequisite is shared by multiple targets, the first target that causes it to be built can determine the inherited variable value for that build.

This behavior matters when designing shared build dependencies.

# 🗁 Target-Specific Assignment Operators

Target-specific variables support assignment operators such as:

```makefile
debug: CFLAGS = -O0 -g
release: CFLAGS := -O2
test: CFLAGS ?= -O0
```

You can also append values:

```makefile
debug: CFLAGS += -g
```

The same general assignment semantics apply, with the variable's scope limited to the target and its prerequisite build context.

# 🗁 Pattern-Specific Variables

Pattern-specific variables apply to targets matching a pattern.

Example:

```makefile
debug/%.o: CFLAGS = -O0 -g
release/%.o: CFLAGS = -O2
```

These assignments can provide different configurations for different groups of generated files.

Pattern-specific variables are useful for separating debug and release build configurations.

# 🗁 The `define` Directive

The `define` directive creates a variable containing multiple lines.

Example:

```makefile
define BUILD_MESSAGE
 echo "Starting build"
 echo "Preparing application"
endef

build:
 $(BUILD_MESSAGE)
```

The contents are expanded when the variable is referenced.

A multi-line variable can contain recipe commands, but each command must still satisfy Make's recipe syntax requirements.

# 🗁 The `undefine` Directive

Use `undefine` to remove a variable definition.

```makefile
APP_NAME := myapp

undefine APP_NAME

show:
 echo "$(APP_NAME)"
```

The reference to `APP_NAME` now expands to an empty string unless another definition supplies its value.

# 🗁 Variable Functions

GNU Make provides built-in functions for transforming and processing variable values.

Examples:

```makefile
SOURCES := main.c utils.c math.c
OBJECTS := $(patsubst %.c,%.o,$(SOURCES))
```

Result:

```text
main.o utils.o math.o
```

Other useful functions include:

```makefile
$(wildcard src/*.c)
$(sort $(SOURCES))
$(filter %.c,$(FILES))
$(notdir $(FILES))
$(dir $(FILES))
$(basename $(FILES))
$(addprefix build/,$(OBJECTS))
$(addsuffix .o,$(NAMES))
```

These functions are particularly useful for generating file lists and organizing build paths.

# 🗁 Command-Line Variable Overrides

You can pass variable values directly when invoking Make.

Example:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra

build:
 $(CC) $(CFLAGS) main.c -o app
```

Override the compiler:

```bash
make CC=clang
```

Override compiler flags:

```bash
make CFLAGS="-O2 -Wall"
```

Override multiple variables:

```bash
make CC=clang CFLAGS="-O2 -Wextra"
```

Command-line assignments normally take precedence over ordinary Makefile assignments.

# 🗁 Passing Variables Through Recursive Make

When one Makefile invokes another Makefile, variables can be passed explicitly.

Example:

```makefile
.PHONY: all

all:
 $(MAKE) -C frontend
 $(MAKE) -C backend
```

The special `MAKE` variable expands to the Make executable being used.

Command-line variable assignments are normally propagated to recursive Make invocations through Make's variable-export mechanisms.

For example:

```bash
make CC=clang
```

The recursive Make processes can receive the command-line assignment.

Using `$(MAKE)` rather than writing `make` directly also allows GNU Make to handle recursive invocation correctly, including jobserver coordination.

# 🗁 Variable Origins

GNU Make provides the `origin` function to identify where a variable came from.

Example:

```makefile
CC ?= gcc

show:
 @echo "Compiler: $(CC)"
 @echo "Origin: $(origin CC)"
```

Possible origins include:

| Origin | Meaning |
|---|---|
| `undefined` | No definition exists. |
| `default` | Built-in default value. |
| `environment` | Imported environment variable. |
| `environment override` | Environment variable overriding Makefile values. |
| `file` | Defined in a Makefile. |
| `command line` | Defined through the Make command line. |
| `override` | Defined using the `override` directive. |
| `automatic` | Automatic variable. |

This is useful when troubleshooting unexpected variable values.

# 🗁 Variable Flavors

GNU Make distinguishes between recursive and simple variables.

Use the `flavor` function to inspect a variable.

```makefile
A = hello
B := world

show:
 @echo "A flavor: $(flavor A)"
 @echo "B flavor: $(flavor B)"
```

Output:

```text
A flavor: recursive
B flavor: simple
```

Understanding variable flavors helps explain when variable references are expanded.

# 🗁 Practical Project Example

Consider a Node.js project:

```text
project/
├── src/
│   ├── index.js
│   └── server.js
├── tests/
├── package.json
└── Makefile
```

Makefile:

```makefile
.DEFAULT_GOAL := help

NODE := node
NPM := npm

APP_NAME := my-application
BUILD_DIR := dist

NODE_ENV ?= development
PORT ?= 3000

SOURCES := $(wildcard src/*.js)

.PHONY: help install dev build test clean

help:
 @echo "Available commands:"
 @echo "  install  Install dependencies"
 @echo "  dev      Start development server"
 @echo "  build    Build application"
 @echo "  test     Run tests"
 @echo "  clean    Remove generated files"

install:
 $(NPM) install

dev:
 NODE_ENV=$(NODE_ENV) PORT=$(PORT) $(NPM) run dev

build:
 NODE_ENV=production $(NPM) run build

test:
 $(NPM) test

clean:
 rm -rf $(BUILD_DIR)
```

Run:

```bash
make help
make install
make dev PORT=4000
make build
make test
make clean
```

This example demonstrates reusable configuration, environment variables, command-line overrides, and target organization.

# 🗁 Common Variable Mistakes

**Using `=` when immediate expansion is expected**

Incorrect for capturing the current value:

```makefile
VERSION = 1.0
RELEASE = $(VERSION)

VERSION = 2.0
```

`RELEASE` expands to `2.0`.

Use `:=` when the value should be captured immediately.

**Using `:=` when deferred expansion is required**

```makefile
MESSAGE := $(NAME)
NAME := Application
```

`MESSAGE` is empty because `NAME` was undefined when `MESSAGE` was assigned.

Use `=` when later definitions should affect the result.

**Overriding command-line variables unintentionally**

An ordinary Makefile assignment generally does not override a command-line assignment.

Use `override` only when overriding that behavior is intentional.

**Assuming Make variables are automatically exported**

A Makefile variable is not necessarily available through the shell environment.

Use `export` when a recipe's external command needs the variable as an environment variable.

**Using undefined variables without checking**

A misspelled variable can silently expand to an empty string.

Use:

```bash
make --warn-undefined-variables
```

**Confusing shell variables with Make variables**

Make expands its variables before passing the recipe to the shell.

To preserve a shell variable reference, escape the dollar sign:

```makefile
show:
 @NAME=Application; echo "$$NAME"
```

Use `$$` when a literal `$` must reach the shell.

# 🗁 Best Practices

* Use `:=` for most configuration variables when immediate expansion is appropriate.
* Use `=` when deferred expansion is required.
* Use `?=` to provide overridable defaults.
* Use `+=` to extend existing configuration.
* Keep compiler and tool settings in variables.
* Use meaningful variable names.
* Use uppercase names for conventional global configuration variables.
* Use `$(MAKE)` for recursive Make invocations.
* Export only variables required by recipe processes.
* Avoid unnecessary `override` assignments.
* Use automatic variables to write reusable recipes.
* Use `origin` and `flavor` when debugging variable behavior.
* Use `make --warn-undefined-variables` to catch configuration mistakes.

# 🗁 Practical Exercises

1. Define `CC`, `CFLAGS`, and `TARGET` variables.
2. Demonstrate the difference between `=` and `:=`.
3. Use `?=` to define a default compiler.
4. Append compiler flags using `+=`.
5. Override a variable from the command line.
6. Export a variable to a recipe's shell environment.
7. Use `$@`, `$<`, and `$^` in a build rule.
8. Create target-specific variables for debug and release builds.
9. Create a multi-line variable using `define`.
10. Use `$(wildcard)` to discover source files.
11. Use `$(patsubst)` to transform source filenames into object filenames.
12. Inspect a variable using `$(origin)` and `$(flavor)`.
13. Write a recursive Makefile that passes configuration to child Makefiles.
14. Use `$$` to reference a shell variable inside a recipe.

# 🗁 Quick Reference

| Operator or function | Purpose |
|---|---|
| `VAR = value` | Recursive assignment. |
| `VAR := value` | Immediate assignment. |
| `VAR ?= value` | Conditional assignment. |
| `VAR += value` | Append a value. |
| `override VAR = value` | Override normal precedence. |
| `export VAR` | Export a variable to recipes. |
| `unexport VAR` | Prevent environment export. |
| `undefine VAR` | Remove a variable definition. |
| `$(VAR)` | Reference a variable. |
| `$@` | Current target. |
| `$<` | First prerequisite. |
| `$^` | All unique prerequisites. |
| `$?` | Newer prerequisites. |
| `$(wildcard ...)` | Find matching files. |
| `$(patsubst ...)` | Replace matching patterns. |
| `$(origin VAR)` | Identify variable origin. |
| `$(flavor VAR)` | Identify variable flavor. |
| `$(value VAR)` | Retrieve a variable's unexpanded definition. |
| `$$` | Pass a literal dollar sign to the shell. |

# 🗁 Conclusion

Variables make GNU Makefiles configurable, reusable, and easier to maintain.

Understanding assignment operators, expansion behavior, environment variables, automatic variables, variable scope, and built-in functions provides the foundation for writing flexible build automation.

Use variables to centralize configuration and keep recipes concise while preserving predictable build behavior.
