# Make Fundamentals

GNU Make is a build automation tool that executes commands based on rules defined in a Makefile.

It helps developers automate repetitive operations, manage dependencies, and rebuild only the files that require updating.

Understanding Make fundamentals is essential before working with advanced Makefile features such as variables, pattern rules, automatic variables, functions, and conditional directives.

# 🗁 What Is a Build System?

A build system automates the process of transforming source files into output files or performing other development tasks.

For example, a C application may contain:

```text
project/
├── src/
│   ├── main.c
│   └── math.c
├── include/
│   └── math.h
└── Makefile
```

Building this application involves compiling source files and linking the resulting object files.

Without automation:

```bash
gcc -Iinclude -c src/main.c -o main.o
gcc -Iinclude -c src/math.c -o math.o
gcc main.o math.o -o app
```

With Make:

```bash
make
```

Make determines which commands need to execute by evaluating the rules and dependency relationships in the Makefile.

# 🗁 How GNU Make Works

GNU Make follows a dependency-driven execution model.

When you request a target, Make:

1. Reads the Makefile.
2. Identifies the requested target.
3. Examines its prerequisites.
4. Updates prerequisites when necessary.
5. Determines whether the target needs rebuilding.
6. Executes the target's recipe when required.

Example:

```makefile
app: main.o math.o
 gcc main.o math.o -o app

main.o: main.c
 gcc -c main.c -o main.o

math.o: math.c
 gcc -c math.c -o math.o
```

Execution:

```bash
make app
```

Make first checks `main.o` and `math.o`. If either object file needs rebuilding, its corresponding recipe executes before the application is linked.

# 🗁 Understanding Targets

A target represents an operation or an output that Make can update.

Targets commonly represent:

* Executable programs.
* Object files.
* Generated source files.
* Documentation.
* Test operations.
* Cleanup operations.
* Deployment tasks.

Example:

```makefile
build:
 mkdir -p dist
```

Execute:

```bash
make build
```

Here, `build` is the target and `mkdir -p dist` is its recipe.

A target does not always have to represent a physical file. It can also represent a logical task.

# 🗁 Understanding Prerequisites

Prerequisites are dependencies that Make checks before updating a target.

Example:

```makefile
app: main.o math.o
 gcc main.o math.o -o app
```

The target `app` depends on:

* `main.o`
* `math.o`

Make checks these prerequisites before executing the linking command.

A target can have multiple prerequisites:

```makefile
report.html: report.md style.css
 pandoc report.md -o report.html
```

This describes that the generated report depends on the Markdown source and stylesheet.

# 🗁 Understanding Recipes

A recipe contains the shell commands Make executes to update a target.

Example:

```makefile
build:
 echo "Building application"
 mkdir -p dist
```

Run:

```bash
make build
```

Each recipe line is normally executed using a separate shell invocation.

For example:

```makefile
example:
 cd /tmp
 pwd
```

The second command does not necessarily execute inside `/tmp`, because the first command's working-directory change does not persist into the next shell invocation.

Use one shell command line when a shared working directory is needed:

```makefile
example:
 cd /tmp && pwd
```

Alternatively, use `.ONESHELL` when a target's recipe should run in one shell:

```makefile
.ONESHELL:

example:
 cd /tmp
 pwd
```

The `.ONESHELL` directive changes recipe execution behavior for the Makefile.

# 🗁 The Tab Requirement

Make normally requires recipe lines to begin with a literal tab character.

Correct:

```makefile
hello:
 echo "Hello"
```

Incorrect:

```makefile
hello:
    echo "Hello"
```

The second example uses spaces instead of a tab and normally causes a `missing separator` error.

Example error:

```text
Makefile:2: *** missing separator. Stop.
```

To fix it, replace the leading spaces on the recipe line with a tab.

# 🗁 Creating Your First Makefile

Create a project directory:

```bash
mkdir make-fundamentals
cd make-fundamentals
```

Create a file named `Makefile`:

```makefile
.PHONY: hello build clean

hello:
 echo "Hello from GNU Make"

build:
 mkdir -p build
 echo "Build completed" > build/output.txt

clean:
 rm -rf build
```

Execute the targets:

```bash
make hello
make build
make clean
```

Inspect the generated output:

```bash
cat build/output.txt
```

The file will exist after running `make build` and will be removed by `make clean`.

# 🗁 Default Target

When Make runs without an explicitly specified target, it normally executes the first eligible target defined in the Makefile.

Example:

```makefile
.PHONY: install test clean

install:
 echo "Installing dependencies"

test:
 echo "Running tests"

clean:
 echo "Cleaning project"
```

Run:

```bash
make
```

The `install` target executes because it is the first target.

You can explicitly define a default goal:

```makefile
.DEFAULT_GOAL := build

.PHONY: install build test

install:
 echo "Installing dependencies"

build:
 echo "Building application"

test:
 echo "Running tests"
```

Now:

```bash
make
```

runs `build`, even though `install` appears first.

# 🗁 Phony Targets

A phony target represents an operation rather than a file that Make should generate.

Common examples include:

* `clean`
* `install`
* `test`
* `lint`
* `format`
* `deploy`
* `help`

Declare phony targets using `.PHONY`:

```makefile
.PHONY: clean test build

clean:
 rm -rf build

test:
 echo "Running tests"

build:
 mkdir -p build
```

Without `.PHONY`, a file named `clean` could make Make consider the `clean` target already up to date.

Example:

```bash
touch clean
make clean
```

If `clean` is not declared phony, Make may skip its recipe because the file already exists and has no prerequisites.

# 🗁 File Targets and Timestamp Checking

Make uses file modification timestamps to determine whether a file target needs updating.

Consider:

```makefile
app: main.c
 gcc main.c -o app
```

The target `app` depends on `main.c`.

If `app` does not exist, Make builds it.

If `main.c` is newer than `app`, Make rebuilds it.

If `app` is newer than `main.c`, Make normally considers it up to date.

```mermaid
flowchart TD
    A["Request app"] --> B{"Does app exist?"}
    B -->|No| E["Run Build Recipe"]
    B -->|Yes| C{"Is main.c newer?"}
    C -->|Yes| E
    C -->|No| D["Target Is Up to Date"]
    E --> F["Update app"]
```

This mechanism is called timestamp-based dependency checking.

# 🗁 Incremental Builds

Incremental builds avoid rebuilding outputs that do not need updating.

Consider this project:

```text
project/
├── main.c
├── math.c
├── math.h
└── Makefile
```

Makefile:

```makefile
app: main.o math.o
 gcc main.o math.o -o app

main.o: main.c math.h
 gcc -c main.c -o main.o

math.o: math.c math.h
 gcc -c math.c -o math.o

.PHONY: clean

clean:
 rm -f main.o math.o app
```

The dependency relationships are:

```mermaid
flowchart TD
    A["main.c"] --> B["main.o"]
    C["math.c"] --> D["math.o"]
    E["math.h"] --> B
    E --> D
    B --> F["app"]
    D --> F
```

If only `main.c` changes, Make rebuilds `main.o` and then relinks `app`.

It does not need to rebuild `math.o`.

This saves time in projects with many source files.

# 🗁 Dependency Graph

A dependency graph describes the relationships between targets and prerequisites.

Example:

```makefile
app: main.o utils.o
 gcc main.o utils.o -o app

main.o: main.c
 gcc -c main.c -o main.o

utils.o: utils.c
 gcc -c utils.c -o utils.o
```

The graph is:

```mermaid
flowchart TD
    A["main.c"] --> B["main.o"]
    C["utils.c"] --> D["utils.o"]
    B --> E["app"]
    D --> E
```

Make uses these relationships to determine execution order.

A prerequisite must be considered before its dependent target is updated.

# 🗁 Multiple Targets

A Makefile can contain multiple independent targets.

```makefile
.PHONY: install build test lint clean

install:
 pnpm install

build:
 pnpm build

test:
 pnpm test

lint:
 pnpm lint

clean:
 rm -rf dist
```

Execute individual tasks:

```bash
make install
make build
make test
make lint
make clean
```

Execute multiple targets:

```bash
make build test lint
```

Make processes the requested targets in the order specified, subject to their dependencies.

# 🗁 Multiple Prerequisites

A target can depend on several files or other targets.

```makefile
release: test lint build
 echo "Release preparation completed"

test:
 echo "Running tests"

lint:
 echo "Checking code quality"

build:
 echo "Building application"
```

Run:

```bash
make release
```

Make first evaluates the prerequisites and then executes the `release` recipe.

This pattern is useful for creating workflows that combine multiple tasks.

# 🗁 Command Execution and Output

By default, Make prints each recipe command before executing it.

Example:

```makefile
hello:
 echo "Hello"
```

Output:

```text
echo "Hello"
Hello
```

Prefix a recipe line with `@` to suppress command echoing:

```makefile
hello:
 @echo "Hello"
```

Output:

```text
Hello
```

Use `make -n` to display commands without executing them:

```bash
make -n build
```

This is useful for inspecting what Make intends to run.

# 🗁 Handling Command Errors

By default, Make stops when a recipe command returns a nonzero exit status.

Example:

```makefile
build:
 echo "Starting build"
 false
 echo "This command will not execute"
```

Run:

```bash
make build
```

Make stops after the `false` command fails.

You can prefix a command with `-` to ignore its failure:

```makefile
clean:
 -rm -rf temporary-directory
 echo "Cleanup completed"
```

Ignoring failures should be intentional. Otherwise, important errors may go unnoticed.

# 🗁 Working With Directories

Make can create directories as prerequisites for generated files.

Example:

```makefile
build/output.txt: input.txt
 mkdir -p build
 cp input.txt build/output.txt
```

The directory is created before the copy operation.

For more reusable directory dependencies, define a separate target:

```makefile
.PHONY: clean

build:
 mkdir -p build

build/output.txt: input.txt | build
 cp input.txt build/output.txt

clean:
 rm -rf build
```

The `|` introduces an order-only prerequisite. The `build` directory must exist before the recipe runs, but changes to the directory's timestamp alone do not cause the output file to rebuild.

# 🗁 Parallel Execution

GNU Make can execute independent prerequisites in parallel.

Example:

```makefile
.PHONY: all test lint build

all: test lint build

test:
 sleep 2
 echo "Tests completed"

lint:
 sleep 2
 echo "Lint completed"

build:
 sleep 2
 echo "Build completed"
```

Run with four job slots:

```bash
make -j4
```

Independent tasks can run concurrently, reducing total execution time.

Do not use parallel execution when tasks have hidden dependencies or require a specific execution order.

# 🗁 Dry Runs and Debugging

GNU Make provides useful options for understanding build behavior.

Display commands without executing them:

```bash
make -n
```

Force targets to rebuild:

```bash
make -B
```

Display why Make considers a target out of date:

```bash
make --debug=b
```

Display Make's database of variables, rules, and other internal information:

```bash
make -p
```

Stop after reading the Makefiles and printing the database:

```bash
make -qp
```

Use these options when investigating unexpected build behavior.

# 🗁 Common Errors

**Missing separator**

Example:

```text
Makefile:2: *** missing separator. Stop.
```

Cause:

* A recipe line starts with spaces instead of a tab.

Solution:

* Replace the leading spaces with a literal tab.

**No rule to make target**

Example:

```text
make: *** No rule to make target 'app'. Stop.
```

Cause:

* The requested target is not defined.
* A required prerequisite is missing.
* The referenced filename is incorrect.

Solution:

* Check target names and prerequisite paths.

**Target is always rebuilt**

Possible causes:

* The target file is not created by the recipe.
* A prerequisite is always newer.
* A phony prerequisite is incorrectly attached to a file target.
* The output timestamp is not updated as expected.

Solution:

* Verify that the recipe creates the expected file and inspect its dependencies.

**Command failed**

Possible causes:

* Invalid command syntax.
* Missing executable.
* Permission problems.
* Compilation errors.

Solution:

* Run the failing command independently and inspect its output.

# 🗁 Best Practices

* Use descriptive target names.
* Declare task-only targets with `.PHONY`.
* Define dependencies explicitly.
* Keep recipes simple and readable.
* Use incremental builds for generated files.
* Prefer `mkdir -p` for safe directory creation.
* Use order-only prerequisites for directory dependencies.
* Avoid ignoring command failures unnecessarily.
* Use dry runs before executing destructive commands.
* Use parallel execution only when dependencies allow it.
* Keep cleanup operations limited to generated files.

# 🗁 Practical Exercises

1. Install GNU Make and verify its version.
2. Create a Makefile containing `hello`, `build`, and `clean` targets.
3. Define a default target and test it with `make`.
4. Create a phony `test` target.
5. Create a target that depends on two other targets.
6. Build a simple C program using separate object files.
7. Modify one source file and observe the incremental build.
8. Use `make -n` to inspect commands without executing them.
9. Run independent targets with `make -j4`.
10. Create a directory prerequisite using an order-only prerequisite.
11. Intentionally introduce a missing-tab error and fix it.
12. Investigate a build using `make --debug=b`.

# 🗁 Quick Reference

| Command or Syntax | Purpose |
|---|---|
| `make` | Run the default target. |
| `make target` | Run a specific target. |
| `make -f file.mk` | Use a custom Makefile. |
| `make -n` | Display commands without executing them. |
| `make -B` | Force targets to rebuild. |
| `make -j4` | Run up to four jobs concurrently. |
| `make --debug=b` | Display basic debugging information. |
| `.PHONY: clean` | Declare a phony target. |
| `.DEFAULT_GOAL := build` | Set the default goal. |
| `@command` | Suppress command echoing. |
| `-command` | Ignore a command's failure. |
| `target: prerequisite` | Define a dependency relationship. |
| `target: prerequisite \| directory` | Define an order-only prerequisite. |

# 🗁 Conclusion

GNU Make automates development tasks through targets, prerequisites, and recipes.

Its dependency-driven execution model enables incremental builds, consistent workflows, and efficient command execution.

Once these fundamentals are understood, more advanced Makefile techniques become easier to learn and apply.
