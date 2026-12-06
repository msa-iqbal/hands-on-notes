# Makefile

A Makefile is a configuration file that contains instructions for GNU Make. It defines targets, prerequisites, recipes, variables, and other directives used to automate development tasks.

Make reads the Makefile and determines which commands need to execute based on the requested targets and their dependencies.

Makefiles are commonly used for:

* Compiling C and C++ applications.
* Automating development workflows.
* Running tests and code quality checks.
* Managing project dependencies.
* Generating documentation.
* Building frontend and backend applications.
* Automating deployment operations.

# 🗁 Makefile Structure

A traditional Makefile rule follows this structure:

```makefile
target: prerequisites
 recipe
```

Example:

```makefile
app: main.c
 gcc main.c -o app
```

Components:

| Component | Description |
|---|---|
| Target | The task or output file to update. |
| Prerequisites | Files or targets required before executing the recipe. |
| Recipe | Shell commands used to update the target. |

A Makefile can contain multiple rules:

```makefile
.PHONY: install build test clean

install:
 pnpm install

build:
 pnpm build

test:
 pnpm test

clean:
 rm -rf dist
```

# 🗁 Creating a Makefile

Create a project directory:

```bash
mkdir makefile-demo
cd makefile-demo
```

Create a file named `Makefile`:

```makefile
.PHONY: hello

hello:
 echo "Hello from Makefile"
```

Execute the target:

```bash
make hello
```

Output:

```text
echo "Hello from Makefile"
Hello from Makefile
```

You can edit the Makefile using any text editor:

```bash
nano Makefile
```

Or use VS Code:

```bash
code Makefile
```

# 🗁 Makefile Naming Conventions

GNU Make recognizes these standard filenames:

| Filename | Priority |
|---|---|
| `GNUmakefile` | First |
| `makefile` | Second |
| `Makefile` | Third |

If multiple recognized files exist, GNU Make selects the first one in this order.

The conventional filename `Makefile` is widely used because it is easily recognizable.

You can also specify a custom filename:

```bash
make -f build.mk
```

Use multiple Makefiles:

```bash
make -f common.mk -f application.mk
```

GNU Make reads them in the specified order.

# 🗁 Rules and Recipes

A rule describes how to update a target.

Example:

```makefile
app: main.o utils.o
 gcc main.o utils.o -o app
```

The target `app` depends on two object files.

A recipe contains one or more shell commands:

```makefile
build:
 mkdir -p dist
 cp config.json dist/
 echo "Build completed"
```

Recipe lines normally begin with a literal tab character.

Incorrect indentation can cause:

```text
Makefile:2: *** missing separator. Stop.
```

Use tabs for recipe indentation unless you explicitly configure an alternative prefix using `.RECIPEPREFIX`.

# 🗁 Multiple Rules

A Makefile can define many independent rules.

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

Run individual targets:

```bash
make install
make build
make test
make lint
make clean
```

Run multiple targets:

```bash
make test lint build
```

# 🗁 Default Target

When no target is specified, GNU Make normally executes the first eligible target.

```makefile
.PHONY: install build test

install:
 pnpm install

build:
 pnpm build

test:
 pnpm test
```

Running:

```bash
make
```

executes `install`.

You can explicitly select the default target:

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

# 🗁 Including Other Makefiles

Large projects can split their Makefile configuration into multiple files.

Example structure:

```text
project/
├── Makefile
├── make/
│   ├── build.mk
│   ├── test.mk
│   └── deploy.mk
└── src/
```

Main Makefile:

```makefile
.DEFAULT_GOAL := help

include make/build.mk
include make/test.mk
include make/deploy.mk

.PHONY: help

help:
 @echo "Available targets:"
 @echo "  build"
 @echo "  test"
 @echo "  deploy"
```

`make/build.mk`:

```makefile
.PHONY: build

build:
 echo "Building application"
```

`make/test.mk`:

```makefile
.PHONY: test

test:
 echo "Running tests"
```

`make/deploy.mk`:

```makefile
.PHONY: deploy

deploy:
 echo "Deploying application"
```

Run:

```bash
make build
make test
make deploy
```

Use `include` when the referenced Makefile must exist. Use `-include` when a missing included file should not immediately cause an error.

# 🗁 Comments in Makefiles

Comments begin with `#`.

```makefile
# Install project dependencies
install:
 pnpm install

# Build application
build:
 pnpm build
```

Comments help explain the purpose of targets and configuration.

For longer files, organize related targets into logical sections.

# 🗁 Line Continuation

Use a backslash to continue a logical line across multiple physical lines.

Example:

```makefile
.PHONY: build

build:
 gcc \
  -Wall \
  -Wextra \
  -O2 \
  main.c \
  -o app
```

This makes long commands easier to read.

Another example:

```makefile
SOURCES = \
 src/main.c \
 src/math.c \
 src/utils.c
```

The variable contains a list of source files.

# 🗁 Recipe Prefixes

GNU Make supports special prefixes at the beginning of recipe lines.

| Prefix | Purpose |
|---|---|
| `@` | Suppress command echoing. |
| `-` | Ignore a command's nonzero exit status. |
| `+` | Execute the command even in certain restricted or dry-run modes. |

Suppress command output:

```makefile
hello:
 @echo "Hello"
```

Ignore a command failure:

```makefile
clean:
 -rm -rf temporary-files
```

Always execute a command even during a dry run:

```makefile
always:
 +echo "This command executes during make -n"
```

Use these prefixes deliberately because they change normal recipe behavior.

# 🗁 Shell Configuration

By default, GNU Make runs each recipe line using a separate shell invocation.

Example:

```makefile
example:
 cd /tmp
 pwd
```

The second command does not inherit the working-directory change from the first command.

Use `&&` to execute commands in the same shell:

```makefile
example:
 cd /tmp && pwd
```

Alternatively, enable `.ONESHELL`:

```makefile
.ONESHELL:

example:
 cd /tmp
 pwd
```

Specify the shell used for recipes:

```makefile
SHELL := /bin/bash

example:
 echo "Using Bash"
 echo "$$BASH_VERSION"
```

Make uses `SHELL` to select the recipe shell. The `$$` syntax passes a literal dollar sign to the shell.

# 🗁 Makefile Directives

Directives control how GNU Make reads and processes its configuration.

Common directives include:

| Directive | Purpose |
|---|---|
| `include` | Include another Makefile. |
| `-include` | Include a file without failing immediately if it is missing. |
| `sinclude` | An alternative spelling of `-include`. |
| `ifdef` | Test whether a variable is defined with a nonempty value. |
| `ifndef` | Test whether a variable is undefined or empty. |
| `ifeq` | Compare two values for equality. |
| `ifneq` | Compare two values for inequality. |
| `define` | Define a multiline variable. |
| `endef` | End a multiline variable definition. |

Example:

```makefile
MODE := development

ifeq ($(MODE),production)
 BUILD_FLAG := -O2
else
 BUILD_FLAG := -O0
endif

.PHONY: build

build:
 echo "Build flag: $(BUILD_FLAG)"
```

# 🗁 Makefile Organization

A maintainable Makefile groups related targets and configuration.

Example:

```makefile
.DEFAULT_GOAL := help

.PHONY: install dev build test lint clean help

install:
 pnpm install

dev:
 pnpm dev

build:
 pnpm build

test:
 pnpm test

lint:
 pnpm lint

clean:
 rm -rf dist

help:
 @echo "Available commands:"
 @echo "  make install"
 @echo "  make dev"
 @echo "  make build"
 @echo "  make test"
 @echo "  make lint"
 @echo "  make clean"
```

This approach creates a simple and consistent interface for project operations.

# 🗁 Practical Full-Stack Project Makefile

Consider a JavaScript application with the following structure:

```text
web-app/
├── src/
├── tests/
├── scripts/
│   └── deploy.sh
├── package.json
├── pnpm-lock.yaml
└── Makefile
```

Create a Makefile:

```makefile
.DEFAULT_GOAL := help

.PHONY: install dev build test lint format clean deploy help

install:
 pnpm install --frozen-lockfile

dev:
 pnpm dev

build:
 pnpm build

test:
 pnpm test

lint:
 pnpm lint

format:
 pnpm format

clean:
 rm -rf dist coverage

deploy: test lint build
 ./scripts/deploy.sh

help:
 @echo "Available commands:"
 @echo "  make install"
 @echo "  make dev"
 @echo "  make build"
 @echo "  make test"
 @echo "  make lint"
 @echo "  make format"
 @echo "  make clean"
 @echo "  make deploy"
```

Run the workflow:

```bash
make install
make dev
```

Prepare a production build:

```bash
make deploy
```

The `deploy` target requires `test`, `lint`, and `build` to complete successfully before its deployment recipe executes.

# 🗁 Visualizing Makefile Processing

```mermaid
flowchart TD
    A["Start GNU Make"] --> B["Locate Makefile"]
    B --> C["Read Makefile"]
    C --> D["Process Variables and Directives"]
    D --> E["Load Included Makefiles"]
    E --> F["Select Requested Target"]
    F --> G["Evaluate Prerequisites"]
    G --> H["Execute Required Recipes"]
    H --> I["Complete Target"]
```

# 🗁 Common Makefile Mistakes

**Using spaces instead of tabs**

Incorrect:

```makefile
build:
    echo "Building"
```

Correct:

```makefile
build:
 echo "Building"
```

**Forgetting `.PHONY`**

Incorrect:

```makefile
clean:
 rm -rf dist
```

If a file named `clean` exists, Make may skip the recipe.

Correct:

```makefile
.PHONY: clean

clean:
 rm -rf dist
```

**Using `$` instead of `$$` in shell variables**

Incorrect:

```makefile
version:
 echo "$$HOME"
```

The example above is correct because Make converts `$$` into a literal `$` before passing the command to the shell.

Using a single `$` would make Make interpret the expression as a Make variable or function reference.

**Assuming directory changes persist between recipe lines**

Incorrect:

```makefile
run:
 cd src
 pwd
```

Correct:

```makefile
run:
 cd src && pwd
```

**Using destructive cleanup commands carelessly**

Avoid broad commands such as:

```makefile
clean:
 rm -rf *
```

Prefer explicit generated directories:

```makefile
clean:
 rm -rf dist build coverage
```

# 🗁 Best Practices

* Use the conventional `Makefile` filename.
* Set `.DEFAULT_GOAL` explicitly in larger projects.
* Declare task-oriented targets as `.PHONY`.
* Use descriptive target names.
* Keep recipes readable and focused.
* Organize large Makefiles with included files.
* Document important configuration and targets.
* Use variables for reusable values.
* Quote shell paths containing spaces.
* Use `$$` when passing shell variables.
* Avoid unnecessary error suppression.
* Review destructive commands carefully.
* Keep build outputs separate from source files.

# 🗁 Practical Exercises

1. Create a Makefile with `hello`, `build`, and `clean` targets.
2. Define a custom default target using `.DEFAULT_GOAL`.
3. Add comments to explain each target.
4. Create a second Makefile and include it from the main Makefile.
5. Practice using `include` and `-include`.
6. Create a recipe that uses line continuation.
7. Use `@` to suppress command echoing.
8. Use `-` to ignore a noncritical cleanup error.
9. Configure `.ONESHELL` and test directory changes.
10. Create a project Makefile for install, development, testing, and deployment.
11. Organize a large Makefile into separate configuration files.
12. Use `make -n` to inspect your project's commands.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `target: prerequisites` | Define a rule. |
| `command` | Define a recipe command. |
| `.PHONY: target` | Declare a phony target. |
| `.DEFAULT_GOAL := target` | Set the default target. |
| `include file.mk` | Include another Makefile. |
| `-include file.mk` | Include an optional Makefile. |
| `# comment` | Add a comment. |
| `\` | Continue a logical line. |
| `@command` | Suppress command echoing. |
| `-command` | Ignore command failure. |
| `$$` | Pass a literal dollar sign to the shell. |
| `.ONESHELL:` | Run each recipe in a single shell. |
| `SHELL := /bin/bash` | Select Bash for recipes. |
| `make -f file.mk` | Use a custom Makefile. |

# 🗁 Conclusion

A Makefile provides a structured way to define and automate project operations.

Understanding rules, recipes, prerequisites, directives, and Makefile organization makes it easier to build maintainable automation workflows.

These concepts provide the foundation for advanced Makefile development, including targets, variables, pattern rules, automatic variables, and functions.
