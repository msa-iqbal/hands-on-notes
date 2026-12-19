# GNU Make Dependencies

Dependencies are relationships between targets and the files or tasks required to produce them.

GNU Make uses dependencies to determine:

* Which targets need to be built.
* Which files must be updated first.
* Whether an existing output is outdated.
* Which recipes must execute.
* Which tasks can safely run in parallel.

A well-designed dependency graph prevents unnecessary work and ensures that build operations happen in the correct order.

Example:

```makefile
app: main.o utils.o
 gcc main.o utils.o -o app

main.o: main.c
 gcc -c main.c -o main.o

utils.o: utils.c
 gcc -c utils.c -o utils.o
```

The executable depends on two object files, and each object file depends on its corresponding source file.

# 🗁 What Is a Dependency?

A dependency is a prerequisite listed after a target.

Syntax:

```makefile
target: prerequisite1 prerequisite2
 recipe
```

Example:

```makefile
app: main.c utils.c
 gcc main.c utils.c -o app
```

Here:

* `app` is the target.
* `main.c` is a prerequisite.
* `utils.c` is another prerequisite.

Make checks the prerequisites before deciding whether to execute the target's recipe.

# 🗁 Dependency Graph

A dependency graph represents the relationships between targets and prerequisites.

Consider:

```makefile
app: main.o utils.o
 gcc main.o utils.o -o app

main.o: main.c
 gcc -c main.c -o main.o

utils.o: utils.c
 gcc -c utils.c -o utils.o
```

The dependency graph is:

```mermaid
flowchart TD
    A["app"] --> B["main.o"]
    A --> C["utils.o"]
    B --> D["main.c"]
    C --> E["utils.c"]
```

Make processes prerequisites before executing the recipe of the dependent target.

# 🗁 How Make Determines Whether a Target Is Out of Date

For ordinary file targets, GNU Make primarily uses file existence and modification timestamps.

A target generally needs updating when:

* The target does not exist.
* A normal prerequisite does not exist and cannot be built.
* A normal prerequisite is newer than the target.

Example:

```makefile
app: main.c
 gcc main.c -o app
```

Suppose:

```text
main.c    10:00
app       10:05
```

The target is newer than its prerequisite, so Make normally considers it up to date.

If `main.c` changes at 10:10, Make rebuilds `app` when requested.

```bash
make app
```

The timestamp comparison is based on filesystem modification times, not on whether file contents actually changed.

# 🗁 Normal Prerequisites

Normal prerequisites establish both dependency ordering and timestamp-based rebuilding.

Example:

```makefile
app: main.c config.h
 gcc -o app main.c
```

Make ensures that the prerequisites are considered before the target recipe runs.

If either prerequisite is newer than `app`, the recipe executes.

Normal prerequisites are appropriate when changes to a file should cause the target to be rebuilt.

# 🗁 Order-Only Prerequisites

An order-only prerequisite must be processed before the target recipe, but its timestamp does not determine whether the target is out of date.

Syntax:

```makefile
target: normal-prerequisites | order-only-prerequisites
 recipe
```

Example:

```makefile
build/app.o: src/app.c | build
 gcc -c src/app.c -o build/app.o

build:
 mkdir -p build
```

Here:

* `src/app.c` is a normal prerequisite.
* `build` is an order-only prerequisite.
* The directory must exist before compilation.
* Changes to the directory timestamp alone do not cause recompilation.

This is useful for directory creation because adding another file to a directory changes its modification timestamp.

# 🗁 Multiple Prerequisites

A target can depend on multiple files or targets.

```makefile
app: main.c utils.c config.h
 gcc -o app main.c utils.c
```

All three prerequisites are considered before the recipe executes.

You can also define dependencies on separate lines using multiple rules with the same target:

```makefile
app: main.c
app: utils.c
app: config.h
 gcc -o app main.c utils.c
```

For ordinary single-colon rules, GNU Make combines the prerequisites from these rules.

A target should not have conflicting recipes across multiple ordinary rules.

# 🗁 Dependency Chains

Dependencies can form chains of related operations.

```makefile
deploy: package

package: build

build: compile

compile: main.o

main.o: main.c
 gcc -c main.c -o main.o
```

The dependency graph is:

```mermaid
flowchart TD
    A["deploy"] --> B["package"]
    B --> C["build"]
    C --> D["compile"]
    D --> E["main.o"]
    E --> F["main.c"]
```

Running:

```bash
make deploy
```

causes Make to evaluate the dependency chain from the source file toward the requested target.

# 🗁 Dependencies Between Tasks

Dependencies are not limited to files.

Phony targets can depend on other phony targets to establish task ordering.

```makefile
.PHONY: deploy test build lint

deploy: test build

build: lint
 @echo "Building application"

lint:
 pnpm lint

test:
 pnpm test
```

Running:

```bash
make deploy
```

ensures that the declared prerequisites are processed before their dependent recipes.

Phony targets are useful for organizing workflows, but they do not provide timestamp-based caching.

# 🗁 File Dependencies vs Task Dependencies

These two dependency types serve different purposes.

| Dependency type | Example | Purpose |
|---|---|---|
| File dependency | `app: main.c` | Rebuild when a file changes. |
| Task dependency | `deploy: test` | Ensure a task is processed first. |
| Order-only dependency | `app.o: app.c \| build` | Ensure a prerequisite exists without timestamp-based rebuilding. |
| Generated-file dependency | `app.o: config.h` | Rebuild when a generated or existing input changes. |

A Makefile often combines all these types.

# 🗁 Generated Dependencies

Some dependencies are generated during the build process.

For example, a C compiler can generate header dependency information while compiling source files.

This helps Make understand which object files depend on which headers.

A common approach is:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra -MMD -MP

SOURCES := main.c utils.c
OBJECTS := $(SOURCES:.c=.o)
DEPS := $(OBJECTS:.o=.d)

.PHONY: all clean

all: app

app: $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

%.o: %.c
 $(CC) $(CFLAGS) -c $< -o $@

-include $(DEPS)

clean:
 rm -f app $(OBJECTS) $(DEPS)
```

The compiler options have specific purposes:

* `-MMD` generates dependency information for user headers.
* `-MP` adds empty rules for referenced headers to help avoid errors when a header has been removed or renamed.
* `-include` loads dependency files if they exist and does not fail when they are initially missing.

For example, compiling `main.c` can generate:

```text
main.d
```

A dependency file may contain:

```makefile
main.o: main.c config.h utils.h
```

Make can then rebuild `main.o` when one of its referenced headers changes.

# 🗁 Dependency File Generation

The dependency generation workflow can be represented as:

```mermaid
flowchart TD
    A["Compile source file"] --> B["Compiler processes headers"]
    B --> C["Generate object file"]
    B --> D["Generate dependency file"]
    D --> E["Make includes dependency file"]
    E --> F["Track source and header relationships"]
    F --> G["Rebuild affected object files when inputs change"]
```

Dependency files are especially important in larger C and C++ projects.

# 🗁 Including Dependency Files

Generated dependency files are commonly included using:

```makefile
-include $(DEPS)
```

The leading hyphen tells Make to ignore missing files and certain errors while trying to include them.

This is important during the first build because dependency files may not exist yet.

Without this behavior, the first build could fail before the compiler has an opportunity to generate the dependency files.

# 🗁 Dependencies With Pattern Rules

Pattern rules can define reusable dependencies for many targets.

Example:

```makefile
OBJECTS := main.o utils.o math.o

%.o: %.c config.h
 gcc -c $< -o $@
```

Each object file depends on:

* Its corresponding source file.
* The shared `config.h` header.

A change to `config.h` causes the affected object files to be rebuilt.

For more accurate dependency tracking, compiler-generated `.d` files are preferable to manually listing every header.

# 🗁 Dependencies With Multiple Outputs

Some build operations generate multiple related files.

GNU Make 4.3 and later supports grouped targets.

Example:

```makefile
parser.c parser.h &: parser.y
 bison -d -o parser.c parser.y
```

Both output files belong to the same grouped rule.

Make understands that the recipe updates the group of outputs together.

Do not confuse grouped targets with ordinary multiple-target rules:

```makefile
file-a file-b: input.txt
 command
```

An ordinary multi-target rule generally represents separate targets sharing a recipe. A grouped rule explicitly states that the outputs are generated together by one invocation.

# 🗁 Dependencies and Parallel Execution

GNU Make can execute independent prerequisites in parallel.

Example:

```makefile
.PHONY: all frontend backend

all: frontend backend

frontend:
 pnpm --dir frontend build

backend:
 pnpm --dir backend build
```

Run:

```bash
make -j2
```

Make can execute `frontend` and `backend` concurrently because neither depends on the other.

However, if the backend requires the frontend build, declare that relationship:

```makefile
.PHONY: all frontend backend

all: backend

backend: frontend
 pnpm --dir backend build

frontend:
 pnpm --dir frontend build
```

The dependency graph controls which operations may safely run in parallel.

# 🗁 Dependency Cycles

A dependency cycle occurs when targets depend on each other, directly or indirectly.

Incorrect example:

```makefile
a: b
b: c
c: a
```

The dependency graph is:

```mermaid
flowchart TD
    A["a"] --> B["b"]
    B --> C["c"]
    C --> A
```

This graph contains a cycle.

GNU Make reports a circular dependency warning and may discard an edge to continue processing.

Avoid circular dependencies by redesigning the build graph so that dependencies flow in one direction.

# 🗁 Dependencies and Phony Targets

A phony target is always considered out of date.

Example:

```makefile
.PHONY: test

test:
 pnpm test
```

Every request to `make test` executes the recipe.

A file target that depends on a phony target will also be considered out of date whenever it is requested.

Example:

```makefile
.PHONY: FORCE

app: FORCE
 gcc main.c -o app

FORCE:
```

This forces the `app` recipe to execute on every request.

Use this pattern only when rebuilding every time is intentional.

# 🗁 The `.WAIT` Special Target

GNU Make provides `.WAIT` to create synchronization points between prerequisite groups when parallel execution is enabled.

Example:

```makefile
.PHONY: all prepare build test

all: prepare .WAIT build test

prepare:
 @echo "Preparing environment"

build:
 @echo "Building application"

test:
 @echo "Running tests"
```

With parallel execution, Make processes prerequisites before `.WAIT` first, then continues with the prerequisites after it.

This can be useful when a Makefile needs staged prerequisite execution without creating an additional target.

For most projects, explicit dependency relationships are easier to understand and maintain.

# 🗁 The `.NOTPARALLEL` Special Target

Use `.NOTPARALLEL` to prevent parallel execution for a Makefile.

```makefile
.NOTPARALLEL:
```

You can also specify targets whose prerequisite processing should be serialized:

```makefile
.NOTPARALLEL: deploy
```

This is useful when build operations cannot safely run concurrently.

However, explicit dependencies are generally preferable because they describe the actual relationships between tasks.

# 🗁 The `.DELETE_ON_ERROR` Special Target

When a recipe fails after modifying its target, the partially generated output may otherwise remain.

Use:

```makefile
.DELETE_ON_ERROR:
```

GNU Make then removes a target if its recipe fails and the target has been modified.

Example:

```makefile
.DELETE_ON_ERROR:

app: main.c
 gcc main.c -o app
```

This helps prevent incomplete build artifacts from being mistaken for valid outputs.

# 🗁 The `.PRECIOUS` Special Target

The `.PRECIOUS` special target prevents Make from deleting specified targets when certain interruptions occur.

Example:

```makefile
.PRECIOUS: %.o
```

This can preserve intermediate files when Make would otherwise remove them.

Use it when preserving generated artifacts is intentional.

# 🗁 The `.SECONDARY` Special Target

GNU Make can automatically delete intermediate files after they are no longer needed.

The `.SECONDARY` special target prevents specified intermediate files from being deleted.

Example:

```makefile
.SECONDARY: intermediate.o
```

To preserve all intermediate files:

```makefile
.SECONDARY:
```

This can be useful when debugging multi-stage build processes.

# 🗁 The `.INTERMEDIATE` Special Target

Use `.INTERMEDIATE` to explicitly identify intermediate targets.

Example:

```makefile
.INTERMEDIATE: temporary.o
```

Make may remove intermediate files when they are no longer needed.

This is useful when a file is required only as a temporary step in a build process.

# 🗁 The `.LOW_RESOLUTION_TIME` Special Target

Some file-copying operations can produce timestamps with lower precision than the original files.

This may cause timestamp comparisons to behave unexpectedly.

GNU Make provides `.LOW_RESOLUTION_TIME` for specific low-resolution timestamp situations.

Example:

```makefile
.LOW_RESOLUTION_TIME: copied-file
```

Use it only when the timestamp precision problem is understood and applies to the listed target.

# 🗁 Checking Dependency Relationships

GNU Make provides several commands for inspecting dependencies.

**Preview commands without executing them:**

```bash
make -n app
```

**Display target execution details:**

```bash
make --trace app
```

**Display implicit-rule debugging information:**

```bash
make --debug=i app
```

**Print Make's database:**

```bash
make -p
```

**Check whether a target needs rebuilding:**

```bash
make -q app
```

The `-q` option uses exit statuses:

| Exit status | Meaning |
|---|---|
| `0` | Target is up to date. |
| `1` | Target needs updating. |
| `2` | An error occurred. |

Example:

```bash
make -q app
echo $?
```

The exit status can be useful in scripts that need to check build freshness.

# 🗁 Practical C Project Example

Consider this project:

```text
project/
├── src/
│   ├── main.c
│   ├── math.c
│   └── utils.c
├── include/
│   ├── math.h
│   └── config.h
├── build/
└── Makefile
```

Makefile:

```makefile
.DEFAULT_GOAL := all

CC := gcc
CFLAGS := -Wall -Wextra -Iinclude -MMD -MP

SOURCES := $(wildcard src/*.c)
OBJECTS := $(patsubst src/%.c,build/%.o,$(SOURCES))
DEPS := $(OBJECTS:.o=.d)

TARGET := build/app

.PHONY: all clean

.DELETE_ON_ERROR:

all: $(TARGET)

$(TARGET): $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

build/%.o: src/%.c | build
 $(CC) $(CFLAGS) -c $< -o $@

build:
 mkdir -p build

-include $(DEPS)

clean:
 rm -rf build
```

Build:

```bash
make
```

The compiler generates object files and dependency files.

If a source file or referenced header changes, Make rebuilds the affected object file and then relinks the application when necessary.

Clean:

```bash
make clean
```

# 🗁 Common Dependency Mistakes

**Forgetting to declare a required dependency**

If a target uses a header but does not depend on it, changing that header may not rebuild the target.

Solution: generate dependency files using compiler options such as `-MMD -MP`.

**Using a normal prerequisite for a directory**

A directory timestamp can change when files are added or removed.

This can cause unnecessary rebuilding.

Solution: use an order-only prerequisite.

**Creating circular dependencies**

Circular relationships prevent a clean dependency graph.

Solution: remove cycles and establish a clear build direction.

**Using phony targets as ordinary file prerequisites**

A phony prerequisite always makes its dependent target out of date.

Solution: use phony prerequisites only when repeated execution is intentional.

**Forgetting generated dependency files during cleanup**

Old `.d` files can remain after cleaning.

Solution: include dependency files in the `clean` target.

**Assuming Make compares file contents**

GNU Make generally uses timestamps and dependency information rather than comparing file contents.

Solution: use correct dependency declarations and reliable generation tools.

# 🗁 Best Practices

* Declare every required prerequisite.
* Use normal prerequisites for files that should trigger rebuilding.
* Use order-only prerequisites for directory creation.
* Generate header dependencies automatically in C and C++ projects.
* Use `-include` for dependency files that may not exist initially.
* Keep dependency graphs acyclic.
* Declare task dependencies explicitly.
* Avoid unnecessary phony prerequisites.
* Use grouped targets when outputs are generated together.
* Use `.DELETE_ON_ERROR` to avoid retaining failed outputs.
* Use parallel builds only when dependency relationships are accurate.
* Inspect dependency behavior with `make --trace` and `make -n`.

# 🗁 Practical Exercises

1. Create a Makefile with an executable depending on three object files.
2. Define source-file dependencies for every object file.
3. Create a dependency chain containing four targets.
4. Use an order-only prerequisite to create a build directory.
5. Create a phony task dependency for testing.
6. Introduce a circular dependency and observe Make's warning.
7. Generate C header dependency files using `-MMD -MP`.
8. Include generated `.d` files using `-include`.
9. Create a grouped target that generates two related files.
10. Test parallel execution with `make -j4`.
11. Use `.DELETE_ON_ERROR` and simulate a failed build.
12. Check whether a target needs rebuilding with `make -q`.
13. Use `.SECONDARY` to preserve an intermediate file.
14. Inspect the dependency graph through Make's debugging output.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `target: prerequisite` | Normal prerequisite. |
| `target: first second` | Multiple prerequisites. |
| `target: normal \| order-only` | Order-only prerequisites. |
| `-include file.d` | Include optional dependency files. |
| `-MMD` | Generate user-header dependencies. |
| `-MP` | Generate empty header targets. |
| `.PHONY: target` | Declare a task-only target. |
| `.WAIT` | Synchronize prerequisite groups. |
| `.NOTPARALLEL:` | Disable parallel execution. |
| `.DELETE_ON_ERROR:` | Delete modified targets after failed recipes. |
| `.PRECIOUS: target` | Preserve specified targets in applicable cleanup situations. |
| `.SECONDARY: target` | Preserve specified intermediate files. |
| `.INTERMEDIATE: target` | Mark a target as intermediate. |
| `make -j4` | Run jobs in parallel. |
| `make -q target` | Check whether a target needs updating. |
| `make --trace target` | Trace target execution. |

# 🗁 Conclusion

Dependencies are the foundation of reliable GNU Make automation.

They tell Make what must exist, what must be updated, and which operations must happen first.

By using normal prerequisites, order-only prerequisites, generated dependency files, and explicit task relationships, you can create build systems that are efficient, predictable, and suitable for parallel execution.
