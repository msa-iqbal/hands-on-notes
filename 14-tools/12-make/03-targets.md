# Make Targets

A target is a named entry in a Makefile that describes an operation or an output GNU Make can update.

Targets are the foundation of Makefile automation. They allow developers to define build operations, execute commands, manage dependencies, and organize development workflows.

Common target names include:

* `all`
* `build`
* `install`
* `test`
* `lint`
* `clean`
* `deploy`
* `help`

Understanding targets is essential for creating reliable and maintainable Makefiles.

# 🗁 Target Syntax

The basic syntax of a Make rule is:

```makefile
target: prerequisites
 recipe
```

Example:

```makefile
build:
 echo "Building application"
```

Here:

* `build` is the target.
* There are no prerequisites.
* `echo "Building application"` is the recipe.

Execute the target:

```bash
make build
```

# 🗁 File Targets

A file target represents an actual file that Make should generate or update.

Example:

```makefile
app: main.c
 gcc main.c -o app
```

Here, `app` is the output file and `main.c` is its prerequisite.

Make compares the modification timestamps of the target and its prerequisites.

* If `app` does not exist, Make executes the recipe.
* If `main.c` is newer than `app`, Make rebuilds it.
* If `app` is newer than `main.c`, Make normally considers it up to date.

Run:

```bash
make app
```

After the executable has been generated, running the same command again may produce:

```text
make: 'app' is up to date.
```

# 🗁 Phony Targets

A phony target represents an operation rather than a generated file.

Examples:

* `clean`
* `test`
* `install`
* `lint`
* `deploy`

Declare phony targets using `.PHONY`.

```makefile
.PHONY: clean test build

clean:
 rm -rf build

test:
 echo "Running tests"

build:
 mkdir -p build
```

Run:

```bash
make clean
make test
make build
```

Declaring these targets as phony prevents a same-named file from incorrectly making Make consider the target up to date.

# 🗁 Default Target

The default target is the target Make executes when no target is explicitly specified.

Example:

```makefile
.PHONY: install build test

install:
 pnpm install

build:
 pnpm build

test:
 pnpm test
```

Run:

```bash
make
```

The `install` target executes because it is the first eligible target.

Set the default target explicitly:

```makefile
.DEFAULT_GOAL := build

.PHONY: install build test

install:
 pnpm install

build:
 pnpm build

test:
 pnpm test
```

Now:

```bash
make
```

executes `build`.

# 🗁 The all Target

The `all` target commonly represents the complete build process.

Example:

```makefile
.PHONY: all compile test package

all: compile test package

compile:
 echo "Compiling application"

test:
 echo "Running tests"

package:
 echo "Packaging application"
```

Run:

```bash
make all
```

Make evaluates the prerequisites before executing the recipe of `all`, if one exists.

The `all` target does not have special built-in behavior. It is a conventional target name.

# 🗁 Multiple Prerequisites

A target can depend on multiple targets or files.

```makefile
.PHONY: release test lint build

release: test lint build
 echo "Preparing release"
```

Run:

```bash
make release
```

Make processes the prerequisites before executing the `release` recipe.

This allows developers to combine several operations into a single workflow.

# 🗁 Multiple Targets

A Makefile can define many independent targets.

```makefile
.PHONY: install dev build test clean

install:
 pnpm install

dev:
 pnpm dev

build:
 pnpm build

test:
 pnpm test

clean:
 rm -rf dist
```

Execute one target:

```bash
make build
```

Execute several targets:

```bash
make test lint build
```

Make processes explicitly requested targets in the order given, subject to their dependency relationships.

# 🗁 Targets Without Recipes

A target can exist without a recipe.

Such targets are useful for grouping dependencies.

```makefile
.PHONY: all test lint build

all: test lint build

test:
 pnpm test

lint:
 pnpm lint

build:
 pnpm build
```

The `all` target has no recipe, but requesting it causes Make to evaluate its prerequisites.

# 🗁 Target Dependencies

Dependencies define the order in which Make evaluates tasks.

Example:

```makefile
.PHONY: deploy test build

deploy: test build
 echo "Deploying application"

test:
 pnpm test

build:
 pnpm build
```

The dependency graph is:

```mermaid
flowchart TD
    A["deploy"] --> B["test"]
    A --> C["build"]
```

Make ensures the prerequisites are updated before the `deploy` recipe executes.

If a prerequisite fails, Make normally stops and does not execute the dependent target's recipe.

# 🗁 Dependency Chains

Targets can depend on other targets, forming a dependency chain.

```makefile
.PHONY: deploy package build test

deploy: package
 echo "Deploying application"

package: build
 echo "Packaging application"

build: test
 echo "Building application"

test:
 echo "Running tests"
```

The execution order is:

```mermaid
flowchart TD
    A["test"] --> B["build"]
    B --> C["package"]
    C --> D["deploy"]
```

Run:

```bash
make deploy
```

Make evaluates the chain from the lowest-level prerequisite toward the requested target.

# 🗁 Order-Only Prerequisites

Sometimes a prerequisite must exist before a recipe executes, but changes to that prerequisite should not trigger a rebuild.

Order-only prerequisites solve this problem.

Syntax:

```makefile
target: normal-prerequisites | order-only-prerequisites
```

Example:

```makefile
build:
 mkdir -p build

build/output.txt: input.txt | build
 cp input.txt build/output.txt
```

Here:

* `input.txt` is a normal prerequisite.
* `build` is an order-only prerequisite.
* The directory must exist before the copy operation.
* A timestamp change to the directory alone does not trigger rebuilding `output.txt`.

This is especially useful when creating output directories.

# 🗁 Grouped Targets

Sometimes one recipe generates multiple output files.

GNU Make supports grouped targets using the `&:` operator.

Example:

```makefile
parser.c parser.h &: parser.y
 bison -d parser.y -o parser.c
```

The recipe generates both `parser.c` and `parser.h`.

Grouped targets tell Make that the outputs are produced together by one recipe.

This feature is available in GNU Make 4.3 and later.

Use grouped targets when multiple files are genuinely generated by the same operation.

# 🗁 Static Pattern Targets

Static pattern rules apply one pattern to a specific list of targets.

Syntax:

```makefile
targets: target-pattern: prerequisite-pattern
 recipe
```

Example:

```makefile
OBJECTS := main.o math.o utils.o

$(OBJECTS): %.o: %.c
 gcc -c $< -o $@
```

This rule describes how each object file is generated from its corresponding C source file.

The symbols `$<` and `$@` are automatic variables:

* `$<` represents the first prerequisite.
* `$@` represents the current target.

Static pattern rules are useful when a known group of files follows the same naming convention.

# 🗁 Double-Colon Rules

GNU Make supports double-colon rules using `::`.

Example:

```makefile
.PHONY: report

report::
 echo "Generating first report"

report::
 echo "Generating second report"
```

When `make report` runs, both recipes can execute independently.

Double-colon rules are different from ordinary single-colon rules.

Use them only when independent rules for the same target are intentional. For ordinary dependency management, single-colon rules are usually preferred.

# 🗁 Pattern-Based Targets

Pattern rules use `%` to match filenames and define reusable build instructions.

Example:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

This rule can generate object files from matching C source files.

For example:

```bash
make main.o
```

If `main.c` exists, Make can use the pattern rule to generate `main.o`.

Pattern rules are especially useful for projects containing many source files.

# 🗁 Forced Targets

A forced target is designed to be considered out of date whenever requested.

A common technique is to use a phony prerequisite:

```makefile
.PHONY: FORCE

config.h: FORCE
 generate-config.sh > config.h

FORCE:
```

Because `FORCE` is phony, `config.h` is considered for rebuilding each time it is requested.

However, always rebuilding generated files may cause unnecessary work.

When possible, prefer dependency-based rebuilding or compare generated content before replacing an output file.

# 🗁 Target-Specific Variables

GNU Make allows variables to be assigned to individual targets.

Example:

```makefile
.PHONY: debug release

debug: CFLAGS = -O0 -g
release: CFLAGS = -O2

debug:
 gcc $(CFLAGS) main.c -o app-debug

release:
 gcc $(CFLAGS) main.c -o app-release
```

Run:

```bash
make debug
make release
```

Each target uses its assigned compiler flags.

Target-specific variables can also be inherited by prerequisites when Make builds them through that target. Shared prerequisites may therefore behave differently depending on which target causes them to be built first.

# 🗁 Target Names With Special Characters

Make supports target names containing many special characters, but some characters have special meaning in Makefile syntax.

For example, a target name containing spaces can be written using escaped spaces:

```makefile
.PHONY: build\ app

build\ app:
 echo "Building application"
```

Run:

```bash
make "build app"
```

In most projects, simple target names without spaces are easier to maintain.

# 🗁 Inspecting Targets

Display the commands Make would execute:

```bash
make -n build
```

Force a target to rebuild:

```bash
make -B build
```

Display debugging information:

```bash
make --debug=b build
```

Print Make's database:

```bash
make -p
```

List available targets by defining a help target:

```makefile
.PHONY: help build test clean

help:
 @echo "Available targets:"
 @echo "  build"
 @echo "  test"
 @echo "  clean"

build:
 echo "Building"

test:
 echo "Testing"

clean:
 rm -rf build
```

Run:

```bash
make help
```

GNU Make does not automatically list every target. The help target must be implemented by the project.

# 🗁 Practical Project Example

Consider a C project:

```text
project/
├── src/
│   ├── main.c
│   ├── math.c
│   └── utils.c
├── include/
│   └── math.h
├── build/
└── Makefile
```

Makefile:

```makefile
.DEFAULT_GOAL := all

CC := gcc
CFLAGS := -Wall -Wextra -Iinclude

SOURCES := src/main.c src/math.c src/utils.c
OBJECTS := $(patsubst src/%.c,build/%.o,$(SOURCES))
TARGET := build/app

.PHONY: all build clean test

all: build

build: $(TARGET)

$(TARGET): $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

build/%.o: src/%.c
 mkdir -p build
 $(CC) $(CFLAGS) -c $< -o $@

test: build
 echo "Running tests"

clean:
 rm -rf build
```

Build the application:

```bash
make
```

Run the test target:

```bash
make test
```

Remove generated files:

```bash
make clean
```

This example demonstrates file targets, prerequisites, pattern rules, variables, and phony targets working together.

# 🗁 Common Target Mistakes

**Forgetting to declare task targets as phony**

A same-named file may cause Make to skip a task.

Solution:

```makefile
.PHONY: clean test
```

**Creating circular dependencies**

Incorrect:

```makefile
a: b
b: a
```

This creates a dependency cycle.

Make reports a circular dependency warning and may ignore an edge. Redesign the dependency graph to remove the cycle.

**Using a target without generating its expected output**

If a file target's recipe does not create or update the target file, Make may execute the recipe repeatedly.

Solution:

* Ensure the recipe creates the expected output.
* Use a phony target for operations that do not generate files.

**Running dependent tasks in parallel incorrectly**

Parallel execution can expose hidden dependencies.

Solution:

* Declare every required dependency.
* Use order-only prerequisites where appropriate.
* Do not rely on the visual order of rules in the Makefile.

# 🗁 Best Practices

* Use descriptive target names.
* Define a clear default target.
* Use `all` for the main build workflow.
* Declare task-only targets as phony.
* Keep file targets connected to real generated files.
* Define dependencies explicitly.
* Use order-only prerequisites for directory creation.
* Use pattern rules for repeated build operations.
* Avoid unnecessary forced rebuilding.
* Use grouped targets for outputs generated together.
* Keep dependency graphs acyclic.
* Use `make -n` before running unfamiliar or destructive targets.

# 🗁 Practical Exercises

1. Create a Makefile with `build`, `test`, `lint`, and `clean` targets.
2. Define `all` as the default target.
3. Make `deploy` depend on `test` and `build`.
4. Create a target with multiple prerequisites.
5. Build a dependency chain containing four targets.
6. Use an order-only prerequisite to create an output directory.
7. Create a pattern rule for compiling C source files.
8. Use grouped targets to generate two related files.
9. Create two double-colon rules for the same target.
10. Define target-specific compiler flags for debug and release builds.
11. Use `make -n` to inspect a target's execution.
12. Introduce and correct a circular dependency.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `target:` | Define a target. |
| `target: prerequisites` | Define target dependencies. |
| `.PHONY: target` | Declare a phony target. |
| `.DEFAULT_GOAL := target` | Set the default goal. |
| `all: build test` | Group common tasks. |
| `target: normal \| order-only` | Define order-only prerequisites. |
| `targets &: prerequisite` | Define grouped targets. |
| `target::` | Define a double-colon rule. |
| `%.o: %.c` | Define a pattern rule. |
| `target: CFLAGS = -O2` | Assign a target-specific variable. |
| `make -n target` | Preview target commands. |
| `make -B target` | Force rebuilding. |

# 🗁 Conclusion

Targets define the tasks and outputs managed by GNU Make.

Understanding file targets, phony targets, default goals, prerequisites, dependency chains, pattern rules, and grouped targets allows developers to create efficient and predictable build workflows.

Well-designed targets also make complex Makefiles easier to understand, maintain, and extend.
