# GNU Make Practical Examples

GNU Make becomes especially useful when its variables, rules, prerequisites, automatic variables, functions, and conditional directives are combined into real build workflows.

This document provides practical Makefile examples ranging from simple compilation to multi-directory projects, automatic dependency generation, testing, debugging, and production-oriented builds.

# 🗁 Example 1: Basic C Program Compilation

Consider a project containing one C source file:

```text
project/
├── Makefile
└── main.c
```

Create `main.c`:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, GNU Make!\n");
    return 0;
}
```

Create the Makefile:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra -std=c11

.PHONY: all clean

all: app

app: main.c
 $(CC) $(CFLAGS) main.c -o app

clean:
 rm -f app
```

Build:

```bash
make
```

Run:

```bash
./app
```

Clean:

```bash
make clean
```

**Concepts demonstrated:**

* Compiler variables.
* Compiler flags.
* Targets and prerequisites.
* Recipes.
* Phony targets.

# 🗁 Example 2: Separate Compilation and Linking

For larger projects, compile each source file separately before linking the object files.

Project structure:

```text
project/
├── Makefile
├── main.c
├── calculator.c
└── calculator.h
```

`calculator.h`:

```c
#ifndef CALCULATOR_H
#define CALCULATOR_H

int add(int a, int b);
int subtract(int a, int b);

#endif
```

`calculator.c`:

```c
#include "calculator.h"

int add(int a, int b)
{
    return a + b;
}

int subtract(int a, int b)
{
    return a - b;
}
```

`main.c`:

```c
#include <stdio.h>
#include "calculator.h"

int main(void)
{
    printf("Addition: %d\n", add(10, 5));
    printf("Subtraction: %d\n", subtract(10, 5));

    return 0;
}
```

Makefile:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra -std=c11

TARGET := app
OBJECTS := main.o calculator.o

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

%.o: %.c
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -f $(OBJECTS) $(TARGET)
```

Build:

```bash
make
```

GNU Make follows this dependency structure:

```mermaid
flowchart TD
    A["main.c"] --> B["main.o"]
    C["calculator.c"] --> D["calculator.o"]
    B --> E["app"]
    D --> E
```

**Important automatic variables:**

* `$@` represents the target.
* `$<` represents the first prerequisite.
* `$^` represents all prerequisites.

# 🗁 Example 3: Automatic Source Discovery

Instead of manually maintaining source and object lists, use the `wildcard` and `patsubst` functions.

Project structure:

```text
project/
├── Makefile
├── src/
│   ├── main.c
│   ├── calculator.c
│   └── utilities.c
└── build/
```

Makefile:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra -std=c11

SRC_DIR := src
BUILD_DIR := build
TARGET := $(BUILD_DIR)/app

SOURCES := $(wildcard $(SRC_DIR)/*.c)
OBJECTS := $(patsubst $(SRC_DIR)/%.c,$(BUILD_DIR)/%.o,$(SOURCES))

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

This approach automatically includes new `.c` files directly inside `src/` when Make reads the Makefile.

# 🗁 Example 4: Debug and Release Builds

Different build environments require different compiler options.

Project structure:

```text
project/
├── Makefile
├── main.c
└── calculator.c
```

Makefile:

```makefile
CC := gcc

BUILD_MODE ?= release

SOURCES := main.c calculator.c
OBJECTS := $(patsubst %.c,build/$(BUILD_MODE)/%.o,$(SOURCES))

TARGET := build/$(BUILD_MODE)/app

COMMON_FLAGS := -Wall -Wextra -std=c11

ifeq ($(BUILD_MODE),debug)
CFLAGS := $(COMMON_FLAGS) -g -O0
else ifeq ($(BUILD_MODE),release)
CFLAGS := $(COMMON_FLAGS) -O2 -DNDEBUG
else
$(error Unsupported BUILD_MODE: $(BUILD_MODE))
endif

.PHONY: all debug release clean

all: $(TARGET)

debug:
 $(MAKE) BUILD_MODE=debug

release:
 $(MAKE) BUILD_MODE=release

$(TARGET): $(OBJECTS)
 mkdir -p $(dir $@)
 $(CC) $(OBJECTS) -o $@

build/$(BUILD_MODE)/%.o: %.c
 mkdir -p $(dir $@)
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -rf build
```

Build debug:

```bash
make debug
```

Build release:

```bash
make release
```

The separate output directories prevent debug and release object files from overwriting one another.

# 🗁 Example 5: Header Dependency Management

A C source file often depends on header files.

Consider:

```text
project/
├── Makefile
├── main.c
├── calculator.c
└── calculator.h
```

A basic rule can explicitly declare header dependencies:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra

OBJECTS := main.o calculator.o

.PHONY: all clean

all: app

app: $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

main.o: main.c calculator.h
 $(CC) $(CFLAGS) -c main.c -o main.o

calculator.o: calculator.c calculator.h
 $(CC) $(CFLAGS) -c calculator.c -o calculator.o

clean:
 rm -f app $(OBJECTS)
```

If `calculator.h` changes, both dependent object files are rebuilt.

For larger projects, maintaining header dependencies manually becomes difficult. Compiler-generated dependency files provide a better solution.

# 🗁 Example 6: Automatic Header Dependency Generation

GCC and Clang support dependency generation through compiler options.

Important options:

| Option | Purpose |
|---|---|
| `-M` | Generate dependency information |
| `-MM` | Generate dependencies excluding system headers |
| `-MD` | Generate dependency files while compiling, including system headers |
| `-MMD` | Generate dependency files while compiling, excluding system headers |
| `-MF` | Specify dependency output file |
| `-MT` | Specify the dependency target |

Project structure:

```text
project/
├── Makefile
├── include/
│   └── calculator.h
├── src/
│   ├── main.c
│   └── calculator.c
└── build/
```

Makefile:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra -std=c11 -Iinclude

SRC_DIR := src
BUILD_DIR := build

SOURCES := $(wildcard $(SRC_DIR)/*.c)
OBJECTS := $(patsubst $(SRC_DIR)/%.c,$(BUILD_DIR)/%.o,$(SOURCES))
DEPFILES := $(OBJECTS:.o=.d)

TARGET := $(BUILD_DIR)/app

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

$(BUILD_DIR)/%.o: $(SRC_DIR)/%.c
 mkdir -p $(BUILD_DIR)
 $(CC) $(CFLAGS) -MMD -MP -MF $(@:.o=.d) -c $< -o $@

-include $(DEPFILES)

clean:
 rm -rf $(BUILD_DIR)
```

The compiler generates dependency files such as:

```text
build/main.d
build/calculator.d
```

Example dependency file:

```makefile
build/main.o: src/main.c include/calculator.h
```

The `-MP` option generates empty rules for header prerequisites. This helps avoid errors if a previously included header is removed.

The `-include` directive allows the first build to proceed even when dependency files do not yet exist.

# 🗁 Example 7: Static Library Creation

GNU Make can automate the creation of static libraries.

A static library is an archive of object files, commonly using the `.a` extension on Unix-like systems.

Project structure:

```text
project/
├── Makefile
├── include/
│   └── calculator.h
├── src/
│   ├── calculator.c
│   └── utilities.c
└── build/
```

Makefile:

```makefile
CC := gcc
AR := ar

CFLAGS := -Wall -Wextra -Iinclude

SRC_DIR := src
BUILD_DIR := build

SOURCES := $(wildcard $(SRC_DIR)/*.c)
OBJECTS := $(patsubst $(SRC_DIR)/%.c,$(BUILD_DIR)/%.o,$(SOURCES))

LIBRARY := $(BUILD_DIR)/libcalculator.a

.PHONY: all clean

all: $(LIBRARY)

$(LIBRARY): $(OBJECTS)
 mkdir -p $(BUILD_DIR)
 $(AR) rcs $@ $^

$(BUILD_DIR)/%.o: $(SRC_DIR)/%.c
 mkdir -p $(BUILD_DIR)
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -rf $(BUILD_DIR)
```

Build:

```bash
make
```

The resulting library:

```text
build/libcalculator.a
```

The `ar rcs` command creates or updates the archive and its symbol index.

# 🗁 Example 8: Multiple Build Targets

A project can define different targets for building, testing, formatting, and cleaning.

Makefile:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra

.PHONY: all build test format clean help

all: build

build:
 $(CC) $(CFLAGS) main.c -o app

test: build
 ./app --test

format:
 clang-format -i *.c *.h

clean:
 rm -f app

help:
 @echo "Available targets:"
 @echo "  all      Build the application"
 @echo "  build    Compile the application"
 @echo "  test     Run tests"
 @echo "  format   Format source files"
 @echo "  clean    Remove generated files"
```

Usage:

```bash
make
make build
make test
make format
make clean
make help
```

The `help` target documents available operations.

The `format` target requires `clang-format` to be installed.

# 🗁 Example 9: Parallel Builds

GNU Make supports parallel execution of independent targets.

Consider:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra

OBJECTS := main.o auth.o database.o logger.o

.PHONY: all clean

all: app

app: $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

%.o: %.c
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -f app $(OBJECTS)
```

Run a parallel build:

```bash
make -j4
```

GNU Make can compile independent object files concurrently.

```mermaid
flowchart TD
    A["make -j4"] --> B["main.o"]
    A --> C["auth.o"]
    A --> D["database.o"]
    A --> E["logger.o"]
    B --> F["app"]
    C --> F
    D --> F
    E --> F
```

Avoid sharing the same generated output file between independent recipes. Parallel builds require correct dependency declarations and safe output paths.

# 🗁 Example 10: Directory Creation

A build system should create output directories when needed.

A reusable directory target:

```makefile
BUILD_DIR := build
OBJECTS := build/main.o build/utils.o

.PHONY: all clean

all: $(OBJECTS)

$(BUILD_DIR):
 mkdir -p $@

$(BUILD_DIR)/%.o: %.c | $(BUILD_DIR)
 gcc -Wall -Wextra -c $< -o $@

clean:
 rm -rf $(BUILD_DIR)
```

The pipe in:

```makefile
$(BUILD_DIR)/%.o: %.c | $(BUILD_DIR)
```

marks the directory as an order-only prerequisite.

It must exist before the recipe runs, but changes to the directory timestamp alone do not make the object file out of date.

# 🗁 Example 11: Command-Line Configuration

Users can customize Makefile variables without editing the file.

Makefile:

```makefile
CC ?= gcc
BUILD_MODE ?= release
PREFIX ?= /usr/local

ifeq ($(BUILD_MODE),debug)
CFLAGS := -g -O0 -Wall -Wextra
else
CFLAGS := -O2 -Wall -Wextra
endif

.PHONY: all install

all:
 @echo "Compiler: $(CC)"
 @echo "Flags: $(CFLAGS)"
 @echo "Install prefix: $(PREFIX)"

install:
 @echo "Installing under $(PREFIX)"
```

Usage:

```bash
make
```

Override the compiler:

```bash
make CC=clang
```

Select debug mode:

```bash
make BUILD_MODE=debug
```

Change the installation prefix:

```bash
make PREFIX=/opt/myapp
```

Command-line variable assignments generally take precedence over ordinary Makefile assignments.

# 🗁 Example 12: Environment Variables

GNU Make imports environment variables into its variable environment.

Makefile:

```makefile
.PHONY: info

info:
 @echo "User: $(USER)"
 @echo "Home: $(HOME)"
 @echo "Shell: $(SHELL)"
```

Run:

```bash
make info
```

You can provide an environment variable:

```bash
APP_ENV=production make info
```

Makefile:

```makefile
APP_ENV ?= development

.PHONY: config

config:
 @echo "Application environment: $(APP_ENV)"
```

The environment value is used unless it is overridden by a higher-precedence assignment.

# 🗁 Example 13: Automatic Version Information

A project can obtain its version from Git and generate a header file.

Makefile:

```makefile
PROJECT_VERSION := 1.0.0
GIT_COMMIT := $(shell git rev-parse --short HEAD 2>/dev/null)
BUILD_DATE := $(shell date +%Y-%m-%d)

.PHONY: all clean

all: version.h

version.h:
 @printf '#define PROJECT_VERSION "%s"\n' "$(PROJECT_VERSION)" > $@
 @printf '#define GIT_COMMIT "%s"\n' "$(GIT_COMMIT)" >> $@
 @printf '#define BUILD_DATE "%s"\n' "$(BUILD_DATE)" >> $@

clean:
 rm -f version.h
```

This creates:

```c
#define PROJECT_VERSION "1.0.0"
#define GIT_COMMIT "..."
#define BUILD_DATE "2026-12-04"
```

The example uses the current build date when Make decides to run the target. Because the target has no prerequisites, it will not automatically regenerate when the date changes if the file already exists.

For always-refreshing metadata, use a phony prerequisite or another deliberate generation strategy.

# 🗁 Example 14: Running Unit Tests

A project can use separate application and test targets.

Project structure:

```text
project/
├── Makefile
├── src/
│   └── calculator.c
├── include/
│   └── calculator.h
└── tests/
    └── test_calculator.c
```

Makefile:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra -Iinclude

BUILD_DIR := build

.PHONY: all test clean

all: $(BUILD_DIR)/app

$(BUILD_DIR):
 mkdir -p $@

$(BUILD_DIR)/app: src/calculator.c src/main.c | $(BUILD_DIR)
 $(CC) $(CFLAGS) $^ -o $@

$(BUILD_DIR)/test_calculator: tests/test_calculator.c src/calculator.c | $(BUILD_DIR)
 $(CC) $(CFLAGS) $^ -o $@

test: $(BUILD_DIR)/test_calculator
 ./$(BUILD_DIR)/test_calculator

clean:
 rm -rf $(BUILD_DIR)
```

Run:

```bash
make test
```

This keeps test compilation separate from the normal application target.

# 🗁 Example 15: Recursive Make for Subdirectories

Large projects may organize independent components into subdirectories.

Project structure:

```text
project/
├── Makefile
├── frontend/
│   └── Makefile
├── backend/
│   └── Makefile
└── shared/
    └── Makefile
```

Top-level Makefile:

```makefile
SUBDIRS := shared backend frontend

.PHONY: all clean $(SUBDIRS)

all: $(SUBDIRS)

$(SUBDIRS):
 $(MAKE) -C $@

clean:
 @for dir in $(SUBDIRS); do \
  $(MAKE) -C $$dir clean; \
 done
```

Each subdirectory has its own Makefile.

For example, `backend/Makefile`:

```makefile
.PHONY: all clean

all:
 @echo "Building backend"

clean:
 @echo "Cleaning backend"
```

Run the top-level build:

```bash
make
```

Run a specific component:

```bash
make backend
```

GNU Make's `$(MAKE)` variable is preferred over a literal `make` command because it preserves important options and recursive Make behavior.

For larger projects, a single top-level dependency graph is often easier to reason about than extensive recursive Make invocations. Recursive Make remains useful when subprojects are intentionally independent.

# 🗁 Example 16: Installation and Uninstallation

GNU Make can automate installation into a configurable prefix.

Makefile:

```makefile
PREFIX ?= /usr/local
BINDIR := $(PREFIX)/bin
TARGET := app

.PHONY: all install uninstall clean

all: $(TARGET)

$(TARGET): main.c
 gcc -Wall -Wextra main.c -o $@

install: $(TARGET)
 install -d $(DESTDIR)$(BINDIR)
 install -m 755 $(TARGET) $(DESTDIR)$(BINDIR)/$(TARGET)

uninstall:
 rm -f $(DESTDIR)$(BINDIR)/$(TARGET)

clean:
 rm -f $(TARGET)
```

Install using the default prefix:

```bash
sudo make install
```

Install into a custom prefix:

```bash
sudo make install PREFIX=/opt/myapp
```

Stage an installation into a temporary directory:

```bash
make install DESTDIR=/tmp/package-root PREFIX=/usr
```

The staged executable will be placed under:

```text
/tmp/package-root/usr/local/bin/app
```

The `DESTDIR` mechanism is commonly used when preparing packages without installing directly into the host filesystem.

# 🗁 Example 17: Dry Runs and Build Inspection

GNU Make provides useful options for inspecting build operations.

Display commands without executing them:

```bash
make -n
```

Print commands as they execute:

```bash
make --trace
```

Show detailed debugging information:

```bash
make --debug=v
```

Display Make's variable and rule database:

```bash
make -p
```

Display the database without executing ordinary targets:

```bash
make -pn
```

Build a specific target:

```bash
make app
```

Force a target to be considered out of date:

```bash
make -B app
```

These options are useful when investigating unexpected rebuilds, missing dependencies, and incorrect recipes.

# 🗁 Example 18: A Practical Multi-Directory C Project

This example combines source discovery, separate object files, header dependency generation, configurable builds, tests, and cleanup.

Project structure:

```text
project/
├── Makefile
├── include/
│   ├── calculator.h
│   └── utilities.h
├── src/
│   ├── main.c
│   ├── calculator.c
│   └── utilities.c
├── tests/
│   └── test_calculator.c
└── build/
```

Makefile:

```makefile
CC := gcc

BUILD_MODE ?= release
BUILD_DIR := build/$(BUILD_MODE)

INCLUDE_DIR := include
SRC_DIR := src
TEST_DIR := tests

COMMON_FLAGS := -Wall -Wextra -std=c11 -I$(INCLUDE_DIR)

ifeq ($(BUILD_MODE),debug)
CFLAGS := $(COMMON_FLAGS) -g -O0
else ifeq ($(BUILD_MODE),release)
CFLAGS := $(COMMON_FLAGS) -O2 -DNDEBUG
else
$(error Unsupported BUILD_MODE: $(BUILD_MODE))
endif

SOURCES := $(wildcard $(SRC_DIR)/*.c)
OBJECTS := $(patsubst $(SRC_DIR)/%.c,$(BUILD_DIR)/%.o,$(SOURCES))
DEPFILES := $(OBJECTS:.o=.d)

TARGET := $(BUILD_DIR)/app

TEST_SOURCE := $(TEST_DIR)/test_calculator.c
TEST_TARGET := $(BUILD_DIR)/test_calculator

.PHONY: all test clean info

all: $(TARGET)

$(TARGET): $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

$(BUILD_DIR)/%.o: $(SRC_DIR)/%.c
 mkdir -p $(BUILD_DIR)
 $(CC) $(CFLAGS) -MMD -MP -MF $(@:.o=.d) -c $< -o $@

$(TEST_TARGET): $(TEST_SOURCE) $(filter-out $(BUILD_DIR)/main.o,$(OBJECTS))
 mkdir -p $(BUILD_DIR)
 $(CC) $(CFLAGS) $^ -o $@

test: $(TEST_TARGET)
 ./$(TEST_TARGET)

info:
 @echo "Build mode: $(BUILD_MODE)"
 @echo "Compiler: $(CC)"
 @echo "Sources: $(SOURCES)"
 @echo "Objects: $(OBJECTS)"
 @echo "Target: $(TARGET)"

-include $(DEPFILES)

clean:
 rm -rf build
```

Build release:

```bash
make
```

Build debug:

```bash
make BUILD_MODE=debug
```

Run tests:

```bash
make test
```

Inspect configuration:

```bash
make info
```

Clean generated files:

```bash
make clean
```

This example assumes `main.c`, `calculator.c`, and `utilities.c` exist and that the test source provides a suitable test entry point. Adapt the test link inputs to the actual functions and modules under test.

# 🗁 Common Makefile Design Mistakes

**Using the same output directory for different configurations**

Debug and release objects should not overwrite each other.

Prefer:

```text
build/debug/
build/release/
```

**Ignoring header dependencies**

A source file may need recompilation when one of its included headers changes.

Use compiler-generated dependency files for larger projects.

**Using wildcard discovery without understanding its scope**

```makefile
SOURCES := $(wildcard src/*.c)
```

This does not discover files in every nested directory.

**Forgetting to declare phony targets**

Targets such as `clean`, `test`, and `install` are commands, not actual output files.

Declare them with `.PHONY`.

**Using unsafe parallel recipes**

Parallel execution can expose race conditions when multiple recipes write to the same file or directory without proper dependencies.

**Deleting directories too broadly**

Use a dedicated build directory for generated artifacts and clean only that directory.

**Using recursive Make unnecessarily**

Prefer a single dependency graph when practical. Use recursive Make when components need genuinely independent build configurations.

# 🗁 Recommended Makefile Structure

For a medium-sized project, organize the Makefile into logical sections:

```makefile
# Toolchain
CC := gcc
AR := ar

# Configuration
BUILD_MODE ?= release
PREFIX ?= /usr/local

# Directories
SRC_DIR := src
INCLUDE_DIR := include
BUILD_DIR := build

# Compiler settings
CFLAGS := -Wall -Wextra -I$(INCLUDE_DIR)

# Source discovery
SOURCES := $(wildcard $(SRC_DIR)/*.c)
OBJECTS := $(patsubst $(SRC_DIR)/%.c,$(BUILD_DIR)/%.o,$(SOURCES))

# Main target
TARGET := $(BUILD_DIR)/app

# Phony targets
.PHONY: all clean test install

# Default target
all: $(TARGET)

# Linking
$(TARGET): $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

# Compilation
$(BUILD_DIR)/%.o: $(SRC_DIR)/%.c
 mkdir -p $(BUILD_DIR)
 $(CC) $(CFLAGS) -c $< -o $@

# Testing
test:
 @echo "Running tests"

# Installation
install: $(TARGET)
 install -d $(DESTDIR)$(PREFIX)/bin
 install -m 755 $(TARGET) $(DESTDIR)$(PREFIX)/bin/

# Cleanup
clean:
 rm -rf $(BUILD_DIR)
```

This structure separates configuration, source discovery, build rules, and maintenance tasks.

# 🗁 Practice Exercises

**Exercise 1: Basic compilation**

Create a Makefile that compiles `main.c` into an executable named `app`.

**Exercise 2: Multiple source files**

Compile three C files into separate object files and link them into one executable.

**Exercise 3: Automatic source discovery**

Use `wildcard` to discover every `.c` file directly inside `src/`.

**Exercise 4: Separate build modes**

Create independent debug and release output directories.

**Exercise 5: Header dependencies**

Use `-MMD` and `-MP` to generate and include dependency files.

**Exercise 6: Static library**

Use `ar` to create a static library from multiple object files.

**Exercise 7: Parallel compilation**

Configure a project so that independent source files can be compiled using:

```bash
make -j4
```

**Exercise 8: Optional features**

Add an `ENABLE_LOGGING` variable that controls a compiler definition.

**Exercise 9: Testing workflow**

Create a `test` target that compiles and runs a separate test executable.

**Exercise 10: Installation**

Add `install` and `uninstall` targets that respect `PREFIX` and `DESTDIR`.

**Exercise 11: Multi-directory project**

Create separate subdirectories for frontend, backend, and shared modules, each with its own Makefile.

**Exercise 12: Complete project**

Build a complete C project that supports:

* Automatic source discovery.
* Separate object files.
* Header dependency generation.
* Debug and release modes.
* Parallel builds.
* Unit tests.
* Installation.
* Cleanup.
* Configuration inspection.

# 🗁 Quick Reference

| Requirement | Makefile technique |
|---|---|
| Compile one source file | Explicit target and recipe |
| Compile multiple files | Object-file prerequisites |
| Convert source paths | `patsubst` |
| Discover source files | `wildcard` |
| Compile with pattern rules | `%.o: %.c` |
| Access target name | `$@` |
| Access first prerequisite | `$<` |
| Access all prerequisites | `$^` |
| Create output directories | `mkdir -p` |
| Generate header dependencies | `-MMD -MP` |
| Include dependency files | `-include` |
| Create static libraries | `ar rcs` |
| Select build configuration | `ifeq` and `ifneq` |
| Support command-line configuration | `?=` and variable overrides |
| Run independent builds concurrently | `make -j` |
| Prevent filename conflicts | `.PHONY` |
| Define directory prerequisites | Order-only prerequisites `|` |
| Inspect commands | `make -n` |
| Debug dependency decisions | `make --debug=v` |
| Inspect Make variables and rules | `make -pn` |
| Install into a staging directory | `DESTDIR` |

GNU Make is most effective when the dependency graph accurately describes the build. Start with explicit rules, introduce pattern rules and functions as repetition grows, and add automatic dependency generation and configuration support as the project becomes more complex.
